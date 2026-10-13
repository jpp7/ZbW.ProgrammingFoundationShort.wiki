# LINQ – Cheatsheet

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

LINQ (Language Integrated Query) erlaubt es, Collections wie Listen oder Arrays mit kompakten, lesbaren Ausdrücken zu filtern, sortieren und transformieren – statt langer manueller Schleifen.

```csharp
// Ohne LINQ – umständlich
var result = new List<string>();
foreach (var p in people)
{
    if (p.Age >= 18)
    {
        result.Add(p.Name);
    }
}

// Mit LINQ – kompakt
var result = people.Where(p => p.Age >= 18).Select(p => p.Name).ToList();
```

Häufige LINQ-Operationen mit kurzen, kopierbaren Beispielen.

```csharp
using System;
using System.Collections.Generic;
using System.Linq;

var people = new List<(string Name, int Age)>
{
    ("Ada", 36), ("Bob", 17), ("Cara", 29), ("Dan", 36)
};

// Filtern (Where)
var adults = people.Where(p => p.Age >= 18);

// Auswählen/Projizieren (Select)
var names = people.Select(p => p.Name);

// Sortieren (OrderBy/ThenBy/Descending)
var ordered = people
    .OrderBy(p => p.Age)
    .ThenBy(p => p.Name);

// Ein einzelnes Element
var firstAdult = people.First(p => p.Age >= 18);   // wirft, wenn keines existiert
var maybeAdult = people.FirstOrDefault(p => p.Age >= 18); // null/(default), wenn keines

// Aggregation
int countAdults = adults.Count();
int sumAges     = people.Sum(p => p.Age);
double avgAge   = people.Average(p => p.Age);
int maxAge      = people.Max(p => p.Age);

// Existenz/Alle
bool anyMinor   = people.Any(p => p.Age < 18);
bool allAdults  = people.All(p => p.Age >= 18);

// Distinct und GroupBy
var distinctAges = people.Select(p => p.Age).Distinct();
var byAge = people.GroupBy(p => p.Age);
foreach (var group in byAge)
{
    Console.WriteLine($"Alter {group.Key}: {string.Join(", ", group.Select(g => g.Name))}");
}

// Join (inner join)
var teams = new List<(string Name, string Person)>
{
    ("A", "Ada"), ("A", "Dan"), ("B", "Cara")
};
var join = people.Join(
    teams,
    p => p.Name,
    t => t.Person,
    (p, t) => new { Team = t.Name, Person = p.Name, p.Age }
);

// ToList/ToArray zur Materialisierung
var list = adults.ToList();
var array = names.ToArray();
```

Tipps:

- IEnumerable ist faul (lazy). Verwende ToList(), wenn du das Ergebnis fixieren willst.
- Achte auf Exceptions bei First/Single; nutze die OrDefault-Varianten, wenn unsicher.
