# Design Patterns Cheat Sheet (C#)

> **Label:** Ausblick / Vertiefung  
> Design Patterns sind freiwilliger Ausblick. Wichtig ist zuerst, die Grundidee zu verstehen.


> **Ausblick:** Design Patterns sind wiederkehrende Lösungsformen. Nutze diese Seite als Überblick, nicht als
> Pflichtliste.

## Überblick

Diese Übersicht zeigt die wichtigsten Design Patterns im C#-Alltag – kurz erklärt mit Minimal-Beispielen.

---

## 1. Factory Pattern

**Zweck:** Objekterzeugung kapseln

```csharp
public interface IFactory
{
    IService Create();
}

public class ServiceFactory : IFactory
{
    public IService Create() => new Service();
}
```

---

## 2. Dependency Injection (IoC)

**Zweck:** Abhängigkeiten von aussen geben

```csharp
public class Service
{
    private readonly IRepository _repo;

    public Service(IRepository repo)
    {
        _repo = repo;
    }
}
```

---

## 3. Repository Pattern

**Zweck:** Datenzugriff kapseln

```csharp
public interface IUserRepository
{
    User Get(int id);
}
```

---

## 4. Strategy Pattern

**Zweck:** Verhalten austauschbar

```csharp
public interface IStrategy
{
    void Execute();
}
```

---

## 5. Observer Pattern

**Zweck:** Events verteilen

```csharp
public class Subject
{
    public event Action? OnChanged;
    public void Notify() => OnChanged?.Invoke();
}

// Usage:
// subject.OnChanged += () => Console.WriteLine("Changed!");
// subject.Notify();
```

---

## 6. Decorator Pattern

**Zweck:** Verhalten erweitern

```csharp
public class LoggingDecorator : IService
{
    private readonly IService _inner;

    public LoggingDecorator(IService inner)
    {
        _inner = inner;
    }

    public void Execute()
    {
        Console.WriteLine("Start");
        _inner.Execute();
        Console.WriteLine("End");
    }
}
```

---

## 7. Singleton Pattern

**Zweck:** Eine Instanz

```csharp
public sealed class Config
{
    private static readonly Lazy<Config> _instance = new(() => new Config());
    public static Config Instance => _instance.Value;
    private Config() { }

    public string Name { get; set; } = "App";
}

// Usage: var name = Config.Instance.Name;
```

---

## 8. Command Pattern

**Zweck:** Aktion als Objekt

```csharp
public interface ICommand
{
    void Execute();
}
```

---

## 9. Mediator Pattern

**Zweck:** Kommunikation zentralisieren

```csharp
public interface IMediator
{
    void Send(ICommand cmd);
}
```

---

## 10. Builder Pattern

**Zweck:** komplexe Objekte bauen

```csharp
var user = new UserBuilder()
    .WithName("Max")
    .Build();
```

---

## 11. Adapter Pattern

**Zweck:** Schnittstellen verbinden

```csharp
public class Adapter : INew
{
    private readonly Old _old;

    public Adapter(Old old) => _old = old;

    public void Run() => _old.DoWork();
}
```

---

## 12. Template Method Pattern

**Zweck:** Ablauf vorgeben

```csharp
public abstract class Process
{
    public void Run()
    {
        Step1();
        Step2();
    }

    protected abstract void Step1();
    protected abstract void Step2();
}
```

---

## 13. Facade Pattern

**Zweck:** Komplexes System vereinfachen

```csharp
public class OrderFacade
{
    private readonly IInventory _inventory;
    private readonly IPayment _payment;
    private readonly IShipping _shipping;

    public OrderFacade(IInventory inventory, IPayment payment, IShipping shipping)
    {
        _inventory = inventory;
        _payment = payment;
        _shipping = shipping;
    }

    public void PlaceOrder(Order order)
    {
        _inventory.Reserve(order.Items);
        _payment.Process(order.Total);
        _shipping.Ship(order.Address);
    }
}
```

---

## 14. Proxy Pattern

**Zweck:** Zugriff kontrollieren / verzögern

```csharp
public class ServiceProxy : IService
{
    private readonly Lazy<IService> _service;

    public ServiceProxy() => _service = new Lazy<IService>(() => new ExpensiveService());

    public void Execute()
    {
        Console.WriteLine("Proxy: Checking access...");
        _service.Value.Execute();
    }
}
```

---

## Fazit

Pattern helfen dir, sauberen Code zu schreiben.
Aber: Verwende sie nur, wenn sie ein Problem lösen.



