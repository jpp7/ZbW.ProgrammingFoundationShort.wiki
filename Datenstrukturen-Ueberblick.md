# Datenstrukturen – Überblick

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du kennst die wichtigsten Datenstrukturen, weisst wann du welche verwendest und kannst sie in C# einsetzen.

Eine Datenstruktur legt fest, **wie Daten organisiert und gespeichert** werden. Die Wahl der richtigen Struktur beeinflusst Lesbarkeit und Effizienz des Programms.

---

## 1. Array

**Idee:** Feste Anzahl von Elementen gleichen Typs, per Index erreichbar.

```csharp
int[] scores = new int[5];
scores[0] = 10;
scores[1] = 20;

string[] names = { "Ada", "Grace", "Linus" };
Console.WriteLine(names[1]); // "Grace"
```

| Eigenschaft | Wert |
|---|---|
| Grösse | Fest (unveränderlich nach Erstellung) |
| Zugriff per Index | O(1) – sehr schnell |
| Einfügen/Löschen | Nicht direkt möglich |
| Geeignet wenn | Anzahl der Elemente bekannt und fix |

---

## 2. List\<T\>

**Idee:** Dynamische Liste – wächst und schrumpft bei Bedarf.

```csharp
var fruits = new List<string>();
fruits.Add("Apfel");
fruits.Add("Banane");
fruits.Remove("Apfel");

Console.WriteLine(fruits.Count);  // 1
Console.WriteLine(fruits[0]);     // "Banane"

foreach (string fruit in fruits)
{
    Console.WriteLine(fruit);
}
```

| Eigenschaft | Wert |
|---|---|
| Grösse | Dynamisch |
| Zugriff per Index | O(1) |
| Einfügen am Ende | O(1) amortisiert |
| Suchen (Contains) | O(n) |
| Geeignet wenn | Anzahl der Elemente unbekannt oder ändert sich |

---

## 3. Dictionary\<TKey, TValue\>

**Idee:** Schlüssel-Wert-Paare – finde einen Wert direkt über seinen Schlüssel.

```csharp
var capitals = new Dictionary<string, string>();
capitals["Switzerland"] = "Bern";
capitals["Germany"]     = "Berlin";

Console.WriteLine(capitals["Switzerland"]); // "Bern"

// Sicher prüfen ob Schlüssel existiert:
if (capitals.TryGetValue("France", out string capital))
{
    Console.WriteLine(capital);
}
else
{
    Console.WriteLine("Nicht gefunden.");
}

// Über alle Einträge iterieren:
foreach (var entry in capitals)
{
    Console.WriteLine($"{entry.Key}: {entry.Value}");
}
```

| Eigenschaft | Wert |
|---|---|
| Zugriff per Schlüssel | O(1) im Mittel |
| Schlüssel müssen eindeutig sein | Ja |
| Geeignet wenn | Schnelles Nachschlagen über einen Schlüssel nötig |

---

## 4. Stack\<T\>

**Idee:** LIFO – Last In, First Out. Das zuletzt Hinzugefügte kommt zuerst heraus (wie ein Tellerstapel).

```csharp
var stack = new Stack<string>();
stack.Push("Erster");
stack.Push("Zweiter");
stack.Push("Dritter");

Console.WriteLine(stack.Peek()); // "Dritter" – nur schauen, nicht entfernen
Console.WriteLine(stack.Pop());  // "Dritter" – entfernen und zurückgeben
Console.WriteLine(stack.Count);  // 2
```

| Eigenschaft | Wert |
|---|---|
| Reihenfolge | LIFO |
| Push / Pop | O(1) |
| Geeignet wenn | Rückgängig-Funktion, Aufrufstapel, Klammerprüfung |

---

## 5. Queue\<T\>

**Idee:** FIFO – First In, First Out. Das zuerst Hinzugefügte kommt zuerst heraus (wie eine Warteschlange).

```csharp
var queue = new Queue<string>();
queue.Enqueue("Erster");
queue.Enqueue("Zweiter");
queue.Enqueue("Dritter");

Console.WriteLine(queue.Peek());    // "Erster" – nur schauen
Console.WriteLine(queue.Dequeue()); // "Erster" – entfernen
Console.WriteLine(queue.Count);     // 2
```

| Eigenschaft | Wert |
|---|---|
| Reihenfolge | FIFO |
| Enqueue / Dequeue | O(1) |
| Geeignet wenn | Aufgabenwarteschlange, Druckaufträge, BFS-Algorithmus |

---

## 6. HashSet\<T\>

**Idee:** Menge von eindeutigen Werten – keine Duplikate, keine Reihenfolge.

```csharp
var tags = new HashSet<string>();
tags.Add("C#");
tags.Add("OOP");
tags.Add("C#"); // wird ignoriert – bereits vorhanden

Console.WriteLine(tags.Count);         // 2
Console.WriteLine(tags.Contains("OOP")); // true – O(1)
```

| Eigenschaft | Wert |
|---|---|
| Duplikate | Nicht erlaubt |
| Contains | O(1) |
| Reihenfolge | Nicht garantiert |
| Geeignet wenn | Duplikate verhindern, schnelles Membership-Check |

---

## 7. Schneller Vergleich

| Struktur | Grösse | Zugriff | Reihenfolge | Hauptvorteil |
|---|---|---|---|---|
| `Array` | Fest | O(1) per Index | Ja | Schnell, einfach |
| `List<T>` | Dynamisch | O(1) per Index | Ja | Flexibel, allgemein |
| `Dictionary<K,V>` | Dynamisch | O(1) per Key | Nein | Schnelles Nachschlagen |
| `Stack<T>` | Dynamisch | Nur Top | LIFO | Undo, Rekursion |
| `Queue<T>` | Dynamisch | Nur Front | FIFO | Warteschlange |
| `HashSet<T>` | Dynamisch | O(1) Contains | Nein | Eindeutigkeit prüfen |

---

## Merksatz

> Wähle die Datenstruktur nach dem, **was du mit den Daten machen willst** – nicht nach dem, was du kennst.
