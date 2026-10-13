# LINQ – Schritt-für-Schritt-Übungen

> **Label:** Üben
> **Ziel:** Du kannst LINQ-Abfragen Schritt für Schritt aufbauen – von einfachen Filtern bis zu Gruppierungen.

Diese Seite ergänzt das [LINQ-Cheatsheet](LINQ). Arbeite die Übungen der Reihe nach durch. Jede Aufgabe baut auf
der vorherigen auf.

---

## Vorbereitung: Gemeinsame Testdaten

Alle Übungen verwenden dieselben Daten. Lege sie einmal am Anfang deines Programms an:

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

// Testdaten
var products = new List<Product>
{
    new Product("Laptop",    1299.00, "Elektronik",  true),
    new Product("Maus",        29.90, "Elektronik",  true),
    new Product("Tisch",      349.00, "Möbel",       true),
    new Product("Stuhl",      189.00, "Möbel",       false),
    new Product("Tastatur",    79.90, "Elektronik",  true),
    new Product("Lampe",       49.00, "Möbel",       true),
    new Product("Monitor",    449.00, "Elektronik",  false),
    new Product("Kabel",        9.90, "Zubehör",     true),
};

// Datenmodell
public class Product
{
    public string Name { get; }
    public double Price { get; }
    public string Category { get; }
    public bool InStock { get; }

    public Product(string name, double price, string category, bool inStock)
    {
        Name = name;
        Price = price;
        Category = category;
        InStock = inStock;
    }

    public override string ToString() => $"{Name} ({Category}) - CHF {Price:F2}";
}
```

---

## Übung 1: Filtern mit `Where`

**Aufgabe:** Gib alle Produkte aus, die mehr als CHF 100.– kosten.

```csharp
// Deine Lösung hier:
var expensive = products.Where(/* ??? */);

foreach (var p in expensive)
{
    Console.WriteLine(p);
}
```

**Erwartete Ausgabe:**

```
Laptop (Elektronik) - CHF 1299.00
Tisch (Möbel) - CHF 349.00
Stuhl (Möbel) - CHF 189.00
Monitor (Elektronik) - CHF 449.00
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var expensive = products.Where(p => p.Price > 100);

foreach (var p in expensive)
{
    Console.WriteLine(p);
}
```

</details>

---

## Übung 2: Mehrere Bedingungen kombinieren

**Aufgabe:** Gib alle Produkte aus, die lagernd (`InStock == true`) UND weniger als CHF 100.– kosten.

```csharp
var affordable = products.Where(/* ??? */);
```

**Erwartete Ausgabe:**

```
Maus (Elektronik) - CHF 29.90
Tastatur (Elektronik) - CHF 79.90
Lampe (Möbel) - CHF 49.00
Kabel (Zubehör) - CHF 9.90
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var affordable = products.Where(p => p.InStock && p.Price < 100);

foreach (var p in affordable)
{
    Console.WriteLine(p);
}
```

</details>

---

## Übung 3: Projizieren mit `Select`

**Aufgabe:** Erstelle eine Liste mit nur den **Namen** aller Produkte (als `List<string>`).

```csharp
var names = products.Select(/* ??? */).ToList();
Console.WriteLine(string.Join(", ", names));
```

**Erwartete Ausgabe:**

```
Laptop, Maus, Tisch, Stuhl, Tastatur, Lampe, Monitor, Kabel
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var names = products.Select(p => p.Name).ToList();
Console.WriteLine(string.Join(", ", names));
```

</details>

---

## Übung 4: Select – Neues Objekt projizieren

**Aufgabe:** Erstelle eine Liste von Strings im Format `"Name: CHF Preis"` für alle lagernden Produkte.

```csharp
var summary = products
    .Where(/* ??? */)
    .Select(/* ??? */)
    .ToList();

foreach (var s in summary)
{
    Console.WriteLine(s);
}
```

**Erwartete Ausgabe:**

```
Laptop: CHF 1299.00
Maus: CHF 29.90
Tisch: CHF 349.00
Tastatur: CHF 79.90
Lampe: CHF 49.00
Kabel: CHF 9.90
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var summary = products
    .Where(p => p.InStock)
    .Select(p => $"{p.Name}: CHF {p.Price:F2}")
    .ToList();

foreach (var s in summary)
{
    Console.WriteLine(s);
}
```

</details>

---

## Übung 5: Sortieren mit `OrderBy` und `OrderByDescending`

**Aufgabe:** Sortiere alle Produkte nach Preis – zuerst das günstigste.

```csharp
var sorted = products.OrderBy(/* ??? */);
```

Dann: Sortiere nach Preis absteigend (teuerstes zuerst).

```csharp
var sortedDesc = products.OrderByDescending(/* ??? */);
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var sorted = products.OrderBy(p => p.Price);
foreach (var p in sorted)
{
    Console.WriteLine(p);
}

Console.WriteLine("---");

var sortedDesc = products.OrderByDescending(p => p.Price);
foreach (var p in sortedDesc)
{
    Console.WriteLine(p);
}
```

</details>

---

## Übung 6: Mehrfach sortieren mit `ThenBy`

**Aufgabe:** Sortiere zuerst nach **Kategorie** (alphabetisch), dann innerhalb der Kategorie nach **Preis** (
aufsteigend).

```csharp
var multiSorted = products
    .OrderBy(/* ??? */)
    .ThenBy(/* ??? */);

foreach (var p in multiSorted)
{
    Console.WriteLine($"{p.Category,-15} {p.Name,-12} CHF {p.Price:F2}");
}
```

**Erwartete Ausgabe:**

```
Elektronik      Maus         CHF 29.90
Elektronik      Tastatur     CHF 79.90
Elektronik      Monitor      CHF 449.00
Elektronik      Laptop       CHF 1299.00
Möbel           Lampe        CHF 49.00
Möbel           Stuhl        CHF 189.00
Möbel           Tisch        CHF 349.00
Zubehör         Kabel        CHF 9.90
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var multiSorted = products
    .OrderBy(p => p.Category)
    .ThenBy(p => p.Price);

foreach (var p in multiSorted)
{
    Console.WriteLine($"{p.Category,-15} {p.Name,-12} CHF {p.Price:F2}");
}
```

</details>

---

## Übung 7: Aggregieren mit `Count`, `Sum`, `Average`, `Min`, `Max`

**Aufgabe:** Berechne folgende Werte und gib sie aus:

1. Wie viele Produkte gibt es total?
2. Wie viele Produkte sind lagernd?
3. Was ist der Gesamtpreis aller lagernden Produkte?
4. Was ist der Durchschnittspreis aller Produkte?
5. Was ist das teuerste und was das günstigste Produkt?

```csharp
int total       = products.Count(/* ??? */);
int inStock     = products.Count(/* ??? */);
double sumStock = products.Where(/* ??? */).Sum(/* ??? */);
double avg      = products.Average(/* ??? */);
double max      = products.Max(/* ??? */);
double min      = products.Min(/* ??? */);

Console.WriteLine($"Total:       {total}");
Console.WriteLine($"Lagernd:     {inStock}");
Console.WriteLine($"Lagerwert:   CHF {sumStock:F2}");
Console.WriteLine($"Durchschnitt: CHF {avg:F2}");
Console.WriteLine($"Teuerst:     CHF {max:F2}");
Console.WriteLine($"Günstigst:   CHF {min:F2}");
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
int total       = products.Count();
int inStock     = products.Count(p => p.InStock);
double sumStock = products.Where(p => p.InStock).Sum(p => p.Price);
double avg      = products.Average(p => p.Price);
double max      = products.Max(p => p.Price);
double min      = products.Min(p => p.Price);

Console.WriteLine($"Total:        {total}");
Console.WriteLine($"Lagernd:      {inStock}");
Console.WriteLine($"Lagerwert:    CHF {sumStock:F2}");
Console.WriteLine($"Durchschnitt: CHF {avg:F2}");
Console.WriteLine($"Teuerst:      CHF {max:F2}");
Console.WriteLine($"Günstigst:    CHF {min:F2}");
```

Ausgabe:

```
Total:        8
Lagernd:      6
Lagerwert:    CHF 1517.70
Durchschnitt: CHF 305.71
Teuerst:      CHF 1299.00
Günstigst:    CHF 9.90
```

</details>

---

## Übung 8: Gruppieren mit `GroupBy`

**Aufgabe:** Gruppiere alle Produkte nach **Kategorie** und gib pro Gruppe den Namen und die Anzahl aus.

```csharp
var groups = products.GroupBy(/* ??? */);

foreach (var group in groups)
{
    Console.WriteLine($"Kategorie: {group.Key} ({group.Count()} Produkte)");
    foreach (var p in group)
    {
        Console.WriteLine($"   - {p.Name}");
    }
}
```

**Erwartete Ausgabe:**

```
Kategorie: Elektronik (4 Produkte)
   - Laptop
   - Maus
   - Tastatur
   - Monitor
Kategorie: Möbel (3 Produkte)
   - Tisch
   - Stuhl
   - Lampe
Kategorie: Zubehör (1 Produkte)
   - Kabel
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var groups = products.GroupBy(p => p.Category);

foreach (var group in groups)
{
    Console.WriteLine($"Kategorie: {group.Key} ({group.Count()} Produkte)");
    foreach (var p in group)
    {
        Console.WriteLine($"   - {p.Name}");
    }
}
```

</details>

---

## Übung 9: Suchen mit `FirstOrDefault` und `Any`

**Aufgabe:**

1. Finde das **erste** Produkt der Kategorie "Möbel" unter CHF 200. Gibt es keines, soll `null` zurückgegeben werden.
2. Prüfe, ob es **irgendein** Produkt gibt, das nicht lagernd ist.

```csharp
var cheapFurniture = products.FirstOrDefault(/* ??? */);
Console.WriteLine(cheapFurniture?.Name ?? "Keines gefunden");

bool hasOutOfStock = products.Any(/* ??? */);
Console.WriteLine($"Nicht lagernd: {hasOutOfStock}");
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var cheapFurniture = products.FirstOrDefault(p => p.Category == "Möbel" && p.Price < 200);
Console.WriteLine(cheapFurniture?.Name ?? "Keines gefunden"); // "Stuhl" – aber Stuhl ist nicht lagernd...

bool hasOutOfStock = products.Any(p => !p.InStock);
Console.WriteLine($"Nicht lagernd: {hasOutOfStock}"); // True
```

> **Hinweis:** `FirstOrDefault` gibt das **erste** passende Element zurück – unabhängig vom Lager. Wenn du nur
> lagernde Produkte willst, ergänze `p.InStock` als weitere Bedingung.

</details>

---

## Übung 10: Alles kombinieren (Abschlussaufgabe)

**Aufgabe:** Erstelle einen Bericht: Pro Kategorie soll der **Gesamtwert der lagernden Produkte** ausgegeben werden –
sortiert nach Gesamtwert absteigend.

```csharp
var report = products
    .Where(/* nur lagernde */)
    .GroupBy(/* nach Kategorie */)
    .Select(g => new
    {
        Category = g.Key,
        TotalValue = g.Sum(/* Preis */)
    })
    .OrderByDescending(/* nach TotalValue */);

foreach (var r in report)
{
    Console.WriteLine($"{r.Category,-15} CHF {r.TotalValue:F2}");
}
```

**Erwartete Ausgabe:**

```
Elektronik      CHF 1408.80
Möbel           CHF 398.00
Zubehör         CHF 9.90
```

<details>
<summary>Lösung anzeigen</summary>

```csharp
var report = products
    .Where(p => p.InStock)
    .GroupBy(p => p.Category)
    .Select(g => new
    {
        Category = g.Key,
        TotalValue = g.Sum(p => p.Price)
    })
    .OrderByDescending(r => r.TotalValue);

foreach (var r in report)
{
    Console.WriteLine($"{r.Category,-15} CHF {r.TotalValue:F2}");
}
```

</details>

---

## Selbstkorrektur nach jeder Übung

- Läuft das Programm ohne Fehler?
- Stimmt die Ausgabe mit der erwarteten überein?
- Hast du `ToList()` nur verwendet, wenn du wirklich eine Liste brauchst?
- Könnte die Abfrage kürzer oder lesbarer geschrieben werden?

---

## Wenn etwas unklar ist

| Problem                | Hilfe                                                    |
|------------------------|----------------------------------------------------------|
| Syntax vergessen       | [LINQ Cheatsheet](LINQ)                                  |
| Begriffe unklar        | [Glossar](Glossar)                                       |
| Lambda-Ausdruck unklar | [Methoden richtig verwenden](Methoden-richtig-verwenden) |
