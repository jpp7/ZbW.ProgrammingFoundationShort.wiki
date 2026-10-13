# C# – Klassen und Methoden (Cheatsheet)

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Kurzer Spickzettel zu grundlegenden OOP‑Bausteinen in C#. Alle Snippets sind so gestaltet, dass du sie direkt kopieren
kannst.

## Klasse, Felder, Eigenschaften, Konstruktor

```csharp
public class Person
{
    // Feld (privat)
    private int _age;

    // Auto-Property (öffentlich)
    public string FirstName { get; set; }
    public string LastName  { get; set; }

    // Readonly-Property (init/ctor)
    public DateTime BirthDate { get; }

    // Berechnete Property (ohne Setter)
    public string FullName => $"{FirstName} {LastName}";

    // Konstruktor
    public Person(string firstName, string lastName, DateTime birthDate)
    {
        FirstName = firstName;
        LastName = lastName;
        BirthDate = birthDate;
        _age = CalculateAge(birthDate);
    }

    // Private Hilfsmethode
    private int CalculateAge(DateTime birthDate)
    {
        var today = DateTime.Today;
        int age = today.Year - birthDate.Year;
        if (birthDate.Date > today.AddYears(-age))
        {
            age--;
        }

        return age;
    }
}
```

## Methoden: Rückgabewerte, Parameter, Überladung

```csharp
public class MathUtil
{
    // Einfache Methode mit Rückgabewert
    public static int Add(int a, int b) 
    {
        return a + b;
    }

    // Überladung
    public static double Add(double a, double b) 
    {
        return a + b;
    }

    // optionale und benannte Parameter
    public static int Power(int baseValue, int exponent = 2) 
    {
        return (int)Math.Pow(baseValue, exponent);
    }

    // out-Parameter
    public static bool TryParsePositiveInt(string? text, out int value)
    {
        if (int.TryParse(text, out value) && value >= 0)
        {
            return true;
        }

        value = 0;
        return false;
    }
}
```

## Statische vs. Instanz-Mitglieder

```csharp
public class Counter
{
    public static int InstancesCreated { get; private set; }

    public int Value { get; private set; }

    public Counter()
    {
        InstancesCreated++;
    }

    public void Increment() => Value++;
}
```

## Schnittstellen (Interfaces) und Implementierung

```csharp
public interface IRepository<T>
{
    void Add(T item);
    IEnumerable<T> GetAll();
}

public class InMemoryRepository<T> : IRepository<T>
{
    private readonly List<T> _items = new();

    public void Add(T item) => _items.Add(item);
    public IEnumerable<T> GetAll() => _items;
}
```

## Abstrakte Klassen und Vererbung

```csharp
public abstract class Shape
{
    public abstract double Area();
}

public class Rectangle : Shape
{
    public double Width { get; }
    public double Height { get; }

    public Rectangle(double width, double height)
    {
        Width = width;
        Height = height;
    }

    public override double Area() => Width * Height;
}
```

## Records (immutable Datenobjekte)

```csharp
public record Customer(string Id, string Name);

// Mit-Expression (kopieren mit Änderung)
var c1 = new Customer("42", "Ada");
var c2 = c1 with { Name = "Grace" };
```

## Access Modifiers (Kurzüberblick)

- public: überall sichtbar
- internal: innerhalb des Projekts sichtbar
- protected: in abgeleiteten Klassen sichtbar
- private: nur in der Klasse sichtbar

## Namensräume und Dateien

```csharp
namespace MyProject.Models;

public class Order
{
    // ...
}
```
