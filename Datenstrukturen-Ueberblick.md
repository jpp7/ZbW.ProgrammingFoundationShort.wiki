# 📦 Datenstrukturen im Überblick

> **Label:** Kern / Vertiefung  
> Diese Seite passt vor allem zu Block 10. Details können über den Kursstoff hinausgehen.


---

## Was ist eine Datenstruktur?

> **Datenstruktur** = Ein Behälter, der Daten organisiert speichert  
> und definiert, **wie** auf sie zugegriffen werden kann.

| Begriff           | Analogie                                |
|-------------------|-----------------------------------------|
| Atomarer Datentyp | Ein einzelner Wert (`int`, `char`)      |
| Datenstruktur     | Ein Behälter für viele Werte mit Regeln |

> 💡 **Merksatz:**  
> Datenstruktur = **wo** du etwas lagerst  
> Algorithmus = **was** du damit machst

---

## 🗒️ List\<T\> – Die Einkaufsliste

**Analogie:** Eine Einkaufsliste — geordnet, beliebig erweiterbar, alles erlaubt.

| Eigenschaft        | Wert                              |
|--------------------|-----------------------------------|
| Geordnet           | ✅ Ja (Index 0, 1, 2, …)           |
| Duplikate          | ✅ Erlaubt                         |
| Zugriff            | Per Index `list[i]` → O(1)        |
| Suche (`Contains`) | O(n) – durchsucht die ganze Liste |

```csharp
var einkauf = new List<string>();
einkauf.Add("Milch");
einkauf.Add("Brot");
einkauf.Add("Milch"); // Duplikat erlaubt

Console.WriteLine(einkauf[0]); // "Milch"
Console.WriteLine(einkauf.Count); // 3
```

**Wann verwenden?**

- Wenn Reihenfolge wichtig ist
- Wenn Duplikate vorkommen dürfen
- Wenn du per Index zugreifen willst

---

## 📚 Stack\<T\> – Der Tellerstapel

**Analogie:** Ein Stapel Teller — der zuletzt abgelegte Teller kommt zuerst wieder weg.

> **LIFO** = Last In, First Out

| Operation | Beschreibung       | Komplexität |
|-----------|--------------------|-------------|
| `Push()`  | Oben drauflegen    | O(1)        |
| `Pop()`   | Obersten nehmen    | O(1)        |
| `Peek()`  | Obersten anschauen | O(1)        |

```csharp
var stapel = new Stack<string>();
stapel.Push("Teller 1");
stapel.Push("Teller 2");
stapel.Push("Teller 3");

Console.WriteLine(stapel.Pop()); // "Teller 3" – letzter rein, erster raus
Console.WriteLine(stapel.Peek()); // "Teller 2" – anschauen ohne nehmen
```

**Wann verwenden?**

- Rückgängig-Funktion (Undo)
- Navigations-History (Browser Zurück-Button)
- Rekursion nachbilden

---

## 🚶 Queue\<T\> – Die Warteschlange

**Analogie:** Eine Kassenschlange — wer zuerst kommt, wird zuerst bedient.

> **FIFO** = First In, First Out

| Operation   | Beschreibung         | Komplexität |
|-------------|----------------------|-------------|
| `Enqueue()` | Hinten anstellen     | O(1)        |
| `Dequeue()` | Vorne herausnehmen   | O(1)        |
| `Peek()`    | Vordersten anschauen | O(1)        |

```csharp
var schlange = new Queue<string>();
schlange.Enqueue("Anna");
schlange.Enqueue("Ben");
schlange.Enqueue("Clara");

Console.WriteLine(schlange.Dequeue()); // "Anna" – erste rein, erste raus
Console.WriteLine(schlange.Peek());    // "Ben"
```

**Wann verwenden?**

- Aufgaben in Reihenfolge abarbeiten (Druckerwarteschlange)
- Nachrichten-Verarbeitung
- Breadth-First Search (Graphen)

---

## 🎫 HashSet\<T\> – Die Gästeliste

**Analogie:** Eine Gästeliste — jeder Name nur einmal, sofortige Prüfung ob jemand drauf steht.

| Eigenschaft   | Wert                   |
|---------------|------------------------|
| Geordnet      | ❌ Nein                 |
| Duplikate     | ❌ Nicht möglich        |
| Zugriff/Suche | O(1) – direkt per Hash |

```csharp
var gaeste = new HashSet<string>();
gaeste.Add("Anna");
gaeste.Add("Ben");
gaeste.Add("Anna"); // wird ignoriert – bereits drin

Console.WriteLine(gaeste.Count);        // 2
Console.WriteLine(gaeste.Contains("Ben")); // true → O(1)!
```

**Wann verwenden?**

- Eindeutige Werte sicherstellen
- Schnell prüfen ob etwas vorhanden ist
- Duplikate entfernen

> 🚀 Erinnerung: `HashSet.Contains()` ist **O(1)** vs. `List.Contains()` mit **O(n)**  
> → [Big-O-Notation](Big-O-Notation)

---

## 📖 Dictionary\<K, V\> – Das Telefonbuch

**Analogie:** Ein Telefonbuch — du suchst einen Namen (Key) und findest sofort die Nummer (Value).

| Eigenschaft | Wert               |
|-------------|--------------------|
| Geordnet    | ❌ Nein (nach Key)  |
| Duplikate   | ❌ Kein Key doppelt |
| Zugriff     | O(1) per Key       |

```csharp
var telefonbuch = new Dictionary<string, string>();
telefonbuch["Anna"] = "079 111 22 33";
telefonbuch["Ben"]  = "079 444 55 66";

Console.WriteLine(telefonbuch["Anna"]); // "079 111 22 33"

// Sicherer Zugriff:
if (telefonbuch.TryGetValue("Clara", out string nummer))
    Console.WriteLine(nummer);
else
    Console.WriteLine("Nicht gefunden");
```

**Wann verwenden?**

- Zuordnung von Schlüssel → Wert
- Schnelles Nachschlagen (Wörterbuch, Cache, Konfiguration)
- Häufigkeiten zählen

---

## 🔗 Singly Linked List – Die Schnitzeljagd

> ⚠️ **Kein eingebauter Typ in C#** — muss selbst implementiert werden.  
> In der Praxis wird stattdessen `LinkedList<T>` verwendet (= Doubly Linked List).  
> Der Abschnitt hier zeigt das **Konzept** dahinter.

**Analogie:** Eine Schnitzeljagd — jeder Hinweis zeigt nur zum nächsten, zurück gibt es keinen Weg.

> Jeder **Knoten** speichert einen Wert und einen Zeiger auf den **nächsten** Knoten.

```
[Anna] → [Ben] → [Clara] → [null]
```

| Eigenschaft       | Wert                              |
|-------------------|-----------------------------------|
| Zugriff per Index | O(n) – muss von vorne durchlaufen |
| Einfügen vorne    | O(1)                              |
| Einfügen hinten   | O(n) – muss bis ans Ende laufen   |
| Löschen           | O(n) – Element zuerst suchen      |

```csharp
// Knotenklasse
public class Node<T>
{
    public T Value { get; set; }
    public Node<T> Next { get; set; }

    public Node(T value) => Value = value;
}

// Aufbau
var anna  = new Node<string>("Anna");
var ben   = new Node<string>("Ben");
var clara = new Node<string>("Clara");

anna.Next  = ben;
ben.Next   = clara;
// clara.Next bleibt null → Ende der Liste

// Durchlaufen
var current = anna;
while (current != null)
{
    Console.WriteLine(current.Value);
    current = current.Next;
}
// Anna → Ben → Clara
```

> 💡 In der Praxis würde man die Knoten in eine eigene Listenklasse kapseln.  
> C# bietet dafür `LinkedList<T>` — eine fertige Doubly Linked List (siehe nächster Abschnitt).

**Wann verwenden?**

- Häufiges Einfügen/Löschen am Anfang
- Wenn Speicher dynamisch wachsen soll
- Wenn kein wahlfreier Zugriff (Index) gebraucht wird

---

## 🔄 Doubly Linked List – Die Zweispurstrasse

**Analogie:** Eine Zweispurstrasse — du kannst vorwärts *und* rückwärts fahren.

> Jeder **Knoten** speichert einen Wert, einen Zeiger auf den **nächsten** und den **vorherigen** Knoten.

```
null ← [Anna] ⇄ [Ben] ⇄ [Clara] → null
```

| Eigenschaft              | Wert |
|--------------------------|------|
| Vorwärts traversieren    | O(n) |
| Rückwärts traversieren   | O(n) |
| Einfügen vorne/hinten    | O(1) |
| Löschen (Knoten bekannt) | O(1) |

```csharp
// In C# ist LinkedList<T> eine Doubly Linked List
var liste = new LinkedList<string>();

liste.AddLast("Anna");
liste.AddLast("Ben");
liste.AddLast("Clara");

// Vorwärts
foreach (var name in liste)
    Console.Write(name + " "); // Anna Ben Clara

// Rückwärts
var node = liste.Last;
while (node != null)
{
    Console.Write(node.Value + " "); // Clara Ben Anna
    node = node.Previous;
}

// Einfügen in der Mitte
var ben = liste.Find("Ben");
liste.AddAfter(ben, "Diana"); // Anna Ben Diana Clara
```

**Wann verwenden?**

- Vorwärts *und* rückwärts navigieren (z.B. Media-Player Playlist)
- Häufiges Einfügen/Löschen in der Mitte
- Implementierung von Deque (Double-Ended Queue)

---

## 🌳 Binary Tree – Der Stammbaum

**Analogie:** Ein Stammbaum — jeder Knoten hat maximal zwei Kinder (links und rechts).

> **Binary Search Tree (BST):** linkes Kind < Elternknoten < rechtes Kind

| Eigenschaft | Wert                                    |
|-------------|-----------------------------------------|
| Geordnet    | ✅ Ja (BST: aufsteigend links → rechts)  |
| Duplikate   | ❌ Nein (im BST)                         |
| Suche       | O(log n) – bei ausgeglichenem Baum      |
| Worst Case  | O(n) – bei entartetem Baum (alle links) |

```
        8
       / \
      3   10
     / \    \
    1   6    14
       / \
      4   7
```

*Suche nach 6: 8 → 3 → 6 — nur 3 Schritte statt alle 7 durchsuchen*

```csharp
// In C#: SortedSet<T> verwendet intern einen Red-Black Tree (ausgeglichener BST)
var baum = new SortedSet<int> { 8, 3, 10, 1, 6, 14, 4, 7 };

foreach (var zahl in baum)
    Console.Write(zahl + " "); // 1 3 4 6 7 8 10 14 – automatisch sortiert!

Console.WriteLine(baum.Contains(6)); // true → O(log n)
```

**Wann verwenden?**

- Sortierte Daten mit schneller Suche
- Wenn häufig eingefügt und gelöscht wird
- Hierarchische Strukturen (Dateisystem, XML)

---

## 🏔️ Heap – Der Prioritätsberg

**Analogie:** Eine Notaufnahme — der Patient mit der höchsten Priorität kommt immer zuerst dran, egal wann er angekommen
ist.

> **Min-Heap:** Das kleinste Element liegt immer oben  
> **Max-Heap:** Das grösste Element liegt immer oben

| Operation         | Komplexität |
|-------------------|-------------|
| Minimum/Maximum   | O(1)        |
| Einfügen          | O(log n)    |
| Minimum entfernen | O(log n)    |

```
Min-Heap:
        1
       / \
      3   5
     / \
    4   8
```

*Das kleinste Element (1) liegt immer an der Wurzel — sofortiger Zugriff.*

```csharp
// In C#: PriorityQueue<TElement, TPriority>
var notaufnahme = new PriorityQueue<string, int>();

notaufnahme.Enqueue("Kopfschmerzen", 3);  // Priorität 3 = niedrig
notaufnahme.Enqueue("Herzinfarkt",   1);  // Priorität 1 = höchste
notaufnahme.Enqueue("Armbruch",      2);  // Priorität 2 = mittel

Console.WriteLine(notaufnahme.Dequeue()); // "Herzinfarkt" – höchste Priorität zuerst
Console.WriteLine(notaufnahme.Dequeue()); // "Armbruch"
Console.WriteLine(notaufnahme.Dequeue()); // "Kopfschmerzen"
```

**Wann verwenden?**

- Aufgaben nach Priorität abarbeiten (Task-Scheduler, Dijkstra)
- Wenn du immer das kleinste/grösste Element brauchst
- Heap Sort

---

## ⚖️ Entscheidungshilfe

| Ich brauche…                                  | Datenstruktur      |
|-----------------------------------------------|--------------------|
| Geordnete Liste, Duplikate erlaubt            | `List<T>`          |
| Nur eindeutige Werte, schnelle Suche          | `HashSet<T>`       |
| Schlüssel → Wert Zuordnung                    | `Dictionary<K,V>`  |
| LIFO (letztes zuerst)                         | `Stack<T>`         |
| FIFO (erstes zuerst)                          | `Queue<T>`         |
| Häufiges Einfügen/Löschen vorne, nur vorwärts | Singly Linked List |
| Vorwärts & rückwärts navigieren               | `LinkedList<T>`    |
| Sortierte Daten, schnelles Suchen/Einfügen    | `SortedSet<T>`     |
| Immer das kleinste/grösste Element zuerst     | `PriorityQueue<>`  |

---

## 🔗 Verwandte Themen

- [Vom-Problem-zum-Algorithmus](Vom-Problem-zum-Algorithmus) – Algorithmus-Bausteine und Vorgehen
- [Big-O-Notation](Big-O-Notation) – Warum die Wahl der Datenstruktur die Performance entscheidet

