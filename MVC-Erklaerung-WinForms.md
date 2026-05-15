# MVC (Model–View–Controller) – Erklaerung + Mini-Beispiel (C#, CH-Schreibweise)

> **Label:** Ausblick / Vertiefung  
> Design Patterns sind freiwilliger Ausblick. Wichtig ist zuerst, die Grundidee zu verstehen.


MVC ist ein Architektur-Pattern fuer UIs und Anwendungen, damit nicht alles in einer Klasse endet und später niemand
mehr weiss, wieso etwas „nur manchmal“ funktioniert.

**Kernidee:** Zuständigkeiten trennen:

- **Model**: Daten + (je nach Architektur) Fachlogik
- **View**: Darstellung / UI
- **Controller**: nimmt Eingaben entgegen und steuert den Ablauf

---

## 1) Warum MVC?

Ohne Struktur passiert schnell das hier:

- UI-Klassen enthalten Datenzugriff, Validierung, Businesslogik und Darstellung gleichzeitig
- jede Änderung am UI kann Logik brechen
- Tests werden schwierig, weil du für jeden Test die UI starten musst

MVC zwingt dich, Verantwortlichkeiten zu trennen. Nicht weil es „schick“ ist, sondern weil du sonst irgendwann weinst.

---

## 2) Die drei Teile

### Model

Das Model repräsentiert den Zustand und die Regeln der Domäne.

- Entities/DTOs (z.B. `Customer`, `Order`)
- Domain-Logik (z.B. Validierung, Berechnungen) oder Services (je nach Architektur)
- optional: Model kann Events/Change-Notifications liefern

**Merksatz:** Model ist die Wahrheit. UI ist nur eine Darstellung davon.

### View

Die View zeigt etwas an und nimmt Eingaben entgegen.

- z.B. Razor-Views (Web), WinForms-Form, WPF-View
- soll möglichst wenig Logik enthalten (keine DB-Queries, keine Businessregeln)

**Merksatz:** View ist „dumm“: anzeigen und Events feuern.

### Controller

Der Controller ist die Steuerzentrale.

- reagiert auf Eingaben/Requests
- ruft Model/Services auf
- entscheidet, was angezeigt wird (welche View, welche Daten)
- in Desktop: Controller triggert typischerweise ein „Render“/„Update“ der View

**Merksatz:** Controller ist der Ablauf. Nicht die Daten. Nicht die UI.

---

## 3) Datenfluss

### Typisch im Web (Request/Response)

```
Browser -> Controller -> Service/Model -> Controller -> View (HTML) -> Browser
```

### Typisch in Desktop-UI (Events)

```
User -> View(Event) -> Controller -> Model/Service -> Controller -> View(Render) -> User
```

Wichtig: In Desktop-Apps ist MVC oft „pragmatisch“ umgesetzt und kommt MVP sehr nahe. Entscheidend ist die Trennung der
Aufgaben.

---

## 4) MVC in WinForms: was ist anders als im Web?

WinForms ist event-basiert und nicht request-basiert. Darum sieht MVC dort oft so aus:

- View feuert Events (Button-Click)
- Controller behandelt Events, lädt Daten, setzt Model-Zustand
- View rendert den Model-Zustand (z.B. `Render(model)`)

In Web-MVC ist die View häufig eine Template-Datei (Razor), in WinForms ist die View eine `Form` (Code + Controls).

---

## 5) Mini-Beispiel: WinForms MVC (einfach, ohne Designer)

### 5.1 Model (Zustand)

```csharp
public sealed class CustomerModel
{
    public Customer? CurrentCustomer { get; private set; }
    public string Error { get; private set; } = "";

    public void SetCustomer(Customer? customer)
    {
        CurrentCustomer = customer;
        Error = "";
    }

    public void SetError(string message)
    {
        CurrentCustomer = null;
        Error = message;
    }
}
```

### 5.2 View-Interface

```csharp
public interface ICustomerView
{
    string CustomerIdText { get; }
    event EventHandler LoadRequested;

    void Render(CustomerModel model);
}
```

### 5.3 Controller

```csharp
public sealed class CustomerController
{
    private readonly ICustomerView _view;
    private readonly CustomerModel _model;
    private readonly ICustomerRepository _repo;

    public CustomerController(ICustomerView view, CustomerModel model, ICustomerRepository repo)
    {
        _view = view;
        _model = model;
        _repo = repo;

        _view.LoadRequested += OnLoadRequested;
        _view.Render(_model); // initial
    }

    private void OnLoadRequested(object? sender, EventArgs e)
    {
        if (!int.TryParse(_view.CustomerIdText, out var id) || id <= 0)
        {
            _model.SetError("Bitte eine gueltige positive Kunden-ID eingeben.");
            _view.Render(_model);
            return;
        }

        var customer = _repo.GetById(id);
        if (customer is null)
        {
            _model.SetError("Kunde nicht gefunden.");
            _view.Render(_model);
            return;
        }

        _model.SetCustomer(customer);
        _view.Render(_model);
    }
}
```

### 5.4 View (Form rendert Model)

```csharp
public void Render(CustomerModel model)
{
    lblName.Text = model.CurrentCustomer?.Name ?? "";
    lblError.Text = model.Error ?? "";
}
```

---

## 6) Vorteile / Nachteile

### Vorteile

- klare Trennung von Darstellung und Ablauf
- Controller und Model lassen sich gut testen (ohne UI)
- im Web sehr etabliert und gut dokumentiert

### Nachteile

- Controller kann „zu fett“ werden, wenn du keine Services/Use-Cases auslagerst
- in Desktop-Apps ist MVC weniger „kanonisch“ als im Web (daher oft MVP/MVVM geeigneter)

---

## 7) Typische Fehler (und wie du sie vermeidest)

- **DB-Query direkt im Button-Click der Form**
    - -> Auslagern in Controller/Service, View nur Event feuern.
- **Businesslogik in der View**
    - -> Regeln ins Model/Domain oder Services.
- **God-Controller**
    - -> Controller schlank halten, Logik in Services/Use-Cases kapseln.
- **View wird zu smart**
    - -> View zeigt, Controller entscheidet.

---

## 8) Merksatz

**MVC:** *Controller steuert, View zeigt, Model ist der Zustand/die Regeln.*



