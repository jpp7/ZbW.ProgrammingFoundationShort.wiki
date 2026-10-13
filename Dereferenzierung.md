# Dereferenzierung, null und Referenzvergleich

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du verstehst den Unterschied zwischen Wert und Referenz, kannst null korrekt prüfen und weisst, wann == und
> Equals unterschiedliche Ergebnisse liefern.

---

## 1. Referenztypen vs. Wertetypen

In C# gibt es zwei grundlegend verschiedene Arten von Typen:

| Typ             | Beispiele                         | Was wird gespeichert?        | Was wird übergeben? |
|-----------------|-----------------------------------|------------------------------|---------------------|
| **Wertetyp**    | `int`, `double`, `bool`, `struct` | Der Wert selbst              | Kopie des Wertes    |
| **Referenztyp** | `string`, Klassen, Arrays         | Eine Referenz auf ein Objekt | Kopie der Referenz  |

> Vereinfachung: Lokale Werttypen liegen oft auf dem Stack, Objekte liegen typischerweise auf dem Heap. Für das
> Programmierverständnis ist wichtiger: Werttypen werden als Wert kopiert, Referenztypen teilen sich ein Objekt.

```csharp
// Wertetyp – Kopie
int a = 5;
int b = a;  // b ist eine Kopie
b = 10;
Console.WriteLine(a); // 5 – unverändert

// Referenztyp – dieselbe Adresse
var list1 = new List<int> { 1, 2, 3 };
var list2 = list1;   // list2 zeigt auf dasselbe Objekt
list2.Add(4);
Console.WriteLine(list1.Count); // 4 – list1 wurde auch verändert!
```

---

## 2. Was ist null?

`null` bedeutet: Diese Variable zeigt auf **kein Objekt**. Sie ist leer.

```csharp
string? name = null; // keine Referenz auf ein Objekt

// Zugriff ohne Prüfung führt zu NullReferenceException:
// Console.WriteLine(name.Length); // ❌ Absturz!

// Korrekt: erst prüfen
if (name != null)
{
    Console.WriteLine(name.Length); // ✅
}
```

---

## 3. Null-Prüfung – verschiedene Varianten

```csharp
string? input = Console.ReadLine();

// Variante 1: klassisch
if (input != null)
{
    Console.WriteLine(input.ToUpper());
}

// Variante 2: string.IsNullOrEmpty
if (!string.IsNullOrEmpty(input))
{
    Console.WriteLine(input.ToUpper());
}

// Variante 3: Null-conditional operator ?.
Console.WriteLine(input?.ToUpper()); // gibt null zurück statt Exception

// Variante 4: Null-coalescing operator ??
string result = input ?? "Kein Wert"; // Fallback wenn null
```

---

## 4. Referenzvergleich vs. Wertvergleich

Das ist ein häufiger Fehler beim Einstieg: Vergleichst du zwei Objekte mit `==`, prüfst du standardmässig, ob sie *
*dieselbe Speicheradresse** haben – nicht ob sie **gleiche Inhalte** haben.

```csharp
// string – Sonderfall: == vergleicht den Inhalt (weil überschrieben)
string s1 = "Hallo";
string s2 = "Hallo";
Console.WriteLine(s1 == s2);     // true – Inhalt gleich
Console.WriteLine(s1.Equals(s2)); // true

// Eigene Klasse – == vergleicht Referenz, nicht Inhalt
var p1 = new Person { Name = "Ada" };
var p2 = new Person { Name = "Ada" };
Console.WriteLine(p1 == p2);      // false – zwei verschiedene Objekte
Console.WriteLine(p1.Equals(p2)); // false (ausser Equals ist überschrieben)

// Dieselbe Referenz
var p3 = p1;
Console.WriteLine(p1 == p3); // true – zeigen auf dasselbe Objekt
```

---

## 5. Dereferenzierung

Dereferenzierung bedeutet: Über eine Referenz auf das Objekt zugreifen, auf das sie zeigt.

```csharp
var person = new Person { Name = "Ada", Age = 36 };
// person ist die Referenz (Adresse)
// person.Name dereferenziert: gehe zur Adresse und lies das Feld Name

Console.WriteLine(person.Name); // Dereferenzierung + Zugriff auf Name
```

Wenn `person` null ist und du trotzdem darauf zugreifst: **NullReferenceException**.

---

## 6. Typischer Fehler: NullReferenceException

```csharp
Person? FindPerson(string name)
{
    // ... sucht in einer Liste – kann null zurückgeben
    return null;
}

var found = FindPerson("Bob");

// ❌ Gefährlich – found könnte null sein
Console.WriteLine(found.Name);

// ✅ Korrekt
if (found != null)
{
    Console.WriteLine(found.Name);
}

// ✅ Modernes C# mit ?.
Console.WriteLine(found?.Name ?? "Nicht gefunden");
```

---

## Merksatz

> Eine Referenz ist wie eine Adresse. `null` bedeutet: Es gibt kein Haus unter dieser Adresse. Bevor du klingelst, prüfe
> ob die Adresse gültig ist.
