# Grundprinzipien – SOLID, KISS, DRY

> **Label:** Kern (KISS, DRY, Single Responsibility) / Vertiefung (übriges SOLID)  
> **Ziel:** Du wendest KISS, DRY und «eine Klasse – eine Aufgabe» im eigenen Code an. Die übrigen SOLID-Prinzipien
> (Open/Closed, Liskov, Interface Segregation, Dependency Inversion) sind Vertiefung – Interfaces kommen im Kurs nur als Bonus vor.

## SOLID

1. **S**ingle Responsibility – Eine Klasse hat genau eine Aufgabe.
2. **O**pen/Closed – Offen für Erweiterung, geschlossen für Änderungen.
3. **L**iskov Substitution – Abgeleitete Klassen müssen wie Basisklassen funktionieren.
4. **I**nterface Segregation – Viele kleine Interfaces statt einem riesigen.
5. **D**ependency Inversion – Abhängigkeiten über Abstraktionen statt konkrete Implementierungen.

**Beispiel: Single Responsibility**

Eine Klasse soll entweder Daten verwalten *oder* ausgeben — nicht beides gleichzeitig.

```csharp
// ❌ Zu viel Verantwortung in einer Klasse
public class Invoice
{
    public decimal Total { get; set; }

    public void Print()
    {
        Console.WriteLine($"Total: {Total}"); // Ausgabe gehört nicht hierher
    }
}

// ✅ Verantwortungen getrennt
public class Invoice
{
    public decimal Total { get; set; }
}

public class InvoicePrinter
{
    public void Print(Invoice invoice)
    {
        Console.WriteLine($"Total: {invoice.Total}");
    }
}
```

## KISS

**Keep It Simple, Stupid** — schreibe einfachen, klaren Code. Keine unnötige Komplexität.

```csharp
// ❌ Unnötig kompliziert
public bool IsAdult(int age)
{
    if (age >= 18)
    {
        return true;
    }
    else
    {
        return false;
    }
}

// ✅ Einfach und direkt
public bool IsAdult(int age)
{
    return age >= 18;
}
```

## DRY

**Don’t Repeat Yourself** — vermeide doppelten Code. Gemeinsam genutzte Logik in Methoden auslagern.

```csharp
// ❌ Code wiederholt sich
double area1 = 4.0 * 6.0;
Console.WriteLine($"Fläche 1: {area1}");

double area2 = 3.0 * 5.0;
Console.WriteLine($"Fläche 2: {area2}");

// ✅ Logik einmal definieren, mehrfach verwenden
static double CalculateArea(double width, double height)
{
    return width * height;
}

Console.WriteLine($"Fläche 1: {CalculateArea(4.0, 6.0)}");
Console.WriteLine($"Fläche 2: {CalculateArea(3.0, 5.0)}");
```

## Merksatz

> **SOLID** = gute Struktur. **KISS** = nicht überdenken. **DRY** = nicht wiederholen.
