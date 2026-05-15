# 📈 Big-O Notation – Laufzeitkomplexität erklärt

> **Label:** Kern / Vertiefung  
> Diese Seite passt vor allem zu Block 10. Details können über den Kursstoff hinausgehen.


---

## 🔤 Was bedeutet das "O"?

**O steht für "Ordnung"** (englisch: *Order of magnitude* = Grössenordnung).

Big O beantwortet eine einzige Frage:

> **„Was passiert mit meinem Code, wenn die Datenmenge 10x grösser wird?"**

Big O misst **nicht** wie lange ein Algorithmus in Sekunden dauert.  
Es misst **wie stark er langsamer wird**, wenn mehr Daten dazukommen.

### Konstanten werden ignoriert

Big O interessiert sich nur für den **dominanten Term**:

| Exakte Formel     | Big O    |
|-------------------|----------|
| `3n`              | O(n)     |
| `5n² + 100n + 99` | O(n²)    |
| `2 * log(n)`      | O(log n) |

Bei grossen n wird alles andere irrelevant – nur der grösste Term zählt.

---

## 📚 Analogie: Buch in der Bibliothek suchen

Stell dir vor, du suchst ein Buch in einer Bibliothek:

| Methode                                     | Beschreibung                  | Big O    |
|---------------------------------------------|-------------------------------|----------|
| Bücher unsortiert, du schaust jedes an      | Ein Buch nach dem anderen     | O(n)     |
| Bücher alphabetisch, du halbierst jedes Mal | Sprung zur Mitte, dann weiter | O(log n) |
| Du vergleichst jedes Buch mit jedem anderen | Doppelte Schleife             | O(n²)    |

Bei 1'000 Büchern? Kein Problem.  
Bei 1'000'000 Büchern? Der Unterschied zwischen **einer Sekunde** und **mehreren Jahren**.

---

## 🔢 Was ist log (Logarithmus)?

Log ist das **Gegenteil von Potenzieren**.

### Zuerst: Potenzieren

```
2³ = 2 × 2 × 2 = 8
```

*„2 hoch 3 ergibt 8"*

### Logarithmus dreht das um

```
log₂(8) = 3
```

*„Wie oft muss ich 2 mit sich selbst multiplizieren, um 8 zu bekommen?"*  
→ Antwort: **3 Mal**

### Tabelle

| Frage          | Antwort | Weil       |
|----------------|---------|------------|
| log₂(2) = ?    | **1**   | 2¹ = 2     |
| log₂(4) = ?    | **2**   | 2² = 4     |
| log₂(8) = ?    | **3**   | 2³ = 8     |
| log₂(16) = ?   | **4**   | 2⁴ = 16    |
| log₂(1024) = ? | **10**  | 2¹⁰ = 1024 |

### Merksatz

> Log fragt: *„Wie oft muss ich halbieren, bis ich bei 1 ankomme?"*

```
1024 → 512 → 256 → 128 → 64 → 32 → 16 → 8 → 4 → 2 → 1
```

= **10 Schritte** für 1024 Elemente. Das ist O(log n)!

---

## 🟦 O(1) – Constant Time

- Laufzeit bleibt **immer gleich**
- Egal ob 10 oder 10'000'000 Einträge
- Der beste Fall überhaupt

```csharp
var first = list[0]; // Direkter Zugriff – immer 1 Schritt
```

---

## 🟩 O(log n) – Logarithmisch

- Wächst **sehr langsam** – einer der effizientesten Algorithmen
- Bei 1'000'000 Elementen: nur ~20 Schritte
- Typisch bei **Binary Search** (halbiert den Suchraum jedes Mal)

```csharp
int BinarySearch(int[] arr, int target)
{
    int left = 0, right = arr.Length - 1;
    while (left <= right)
    {
        int mid = (left + right) / 2;
        if (arr[mid] == target) return mid;
        if (arr[mid] < target) left = mid + 1;
        else right = mid - 1;
    }
    return -1;
}
```

---

## 🟨 O(n) – Linear

- Laufzeit wächst **direkt proportional**
- Doppelt so viele Daten → doppelt so lange
- Typisch bei einfachem Durchlaufen einer Liste

```csharp
foreach (var item in list)
{
    Console.WriteLine(item); // Jedes Element einmal anschauen
}
```

---

## 🟧 O(n log n) – Log-Linear

- Typisch für **gute Sortieralgorithmen**
- Entsteht, wenn n Elemente je O(log n) Schritte benötigen
- Merge Sort, Heap Sort: immer O(n log n)
- ⚠️ Quick Sort: durchschnittlich O(n log n), **Worst Case O(n²)**!  
  → passiert bei bereits sortierten Daten + ungünstigem Pivot (z.B. immer das erste Element)

---

## 🟥 O(n²) – Quadratisch

- Jede Operation hängt von jeder anderen ab
- Bei 10x mehr Daten → **100x langsamer**
- Typisch bei verschachtelten Schleifen

```csharp
for (int i = 0; i < n; i++)
{
    for (int j = 0; j < n; j++)
    {
        // Bubble Sort, Selection Sort
    }
}
```

---

## 🟪 O(2ⁿ) – Exponentiell

- Verdoppelt sich mit **jedem zusätzlichen Element**
- Bei n=30: bereits über **1 Milliarde** Operationen
- Klassisches Beispiel: rekursives Fibonacci ohne Memoization

```csharp
// Jeder Aufruf erzeugt 2 weitere → Baum mit 2^n Knoten
int Fib(int n) => n <= 1 ? n : Fib(n - 1) + Fib(n - 2);
```

> 💡 **Tipp:** Mit Memoization (Dynamic Programming) auf O(n) reduzierbar!

---

## 🟫 O(n!) – Fakultät

### Was ist n! ?

Fakultät bedeutet: alle Zahlen von 1 bis n miteinander multiplizieren.

```
1! = 1
2! = 2 × 1 = 2
3! = 3 × 2 × 1 = 6
4! = 4 × 3 × 2 × 1 = 24
5! = 5 × 4 × 3 × 2 × 1 = 120
```

**Analogie:** Wie viele Reihenfolgen gibt es, um 5 Personen auf 5 Stühle zu setzen?  
→ 5 × 4 × 3 × 2 × 1 = **120 Möglichkeiten**

Das Wachstum ist brutal:

| n  | n!                        |
|----|---------------------------|
| 1  | 1                         |
| 3  | 6                         |
| 5  | 120                       |
| 8  | 40'320                    |
| 10 | 3'628'800                 |
| 15 | 1'307'674'368'000         |
| 20 | 2'432'902'008'176'640'000 |

- Die **schlimmste** Komplexitätsklasse
- Nur für sehr kleine Inputs sinnvoll (n < 10)

```csharp
// Beispiel: Alle Permutationen berechnen (Travelling Salesman Brute-Force)
void Permutations(int[] arr, int start)
{
    if (start == arr.Length) { /* Lösung verarbeiten */ return; }
    for (int i = start; i < arr.Length; i++)
    {
        Swap(arr, start, i);
        Permutations(arr, start + 1);
        Swap(arr, start, i);
    }
}
```

---

## ⚖️ Zusammenfassung

| Komplexität | Name          | Bewertung     | Bei n=1000         |
|-------------|---------------|---------------|--------------------|
| O(1)        | Konstant      | ✅ Perfekt     | 1 Schritt          |
| O(log n)    | Logarithmisch | ✅ Sehr gut    | ~10 Schritte       |
| O(n)        | Linear        | 🟡 OK         | 1'000 Schritte     |
| O(n log n)  | Log-Linear    | 🟡 Gut genug  | ~10'000 Schritte   |
| O(n²)       | Quadratisch   | ⚠️ Vorsicht   | 1'000'000 Schritte |
| O(2ⁿ)       | Exponentiell  | ❌ Schlecht    | 10^301 Schritte    |
| O(n!)       | Fakultät      | ❌ Katastrophe | unvorstellbar      |

---

## 🔗 Praxisbeispiel

Ein konkretes Beispiel für O(1) vs. O(n) findest du in [Vom-Problem-zum-Algorithmus](Vom-Problem-zum-Algorithmus) — dort wird gezeigt, warum
`HashSet` gegenüber `List` einen **600x Geschwindigkeitsvorteil** hat.

---

## 💡 Fazit & Faustregel

> **Alles bis O(n log n) ist in den meisten Fällen akzeptabel.**  
> **Ab O(n²) kritisch hinterfragen!**

Big O hilft dir zu verstehen:

- Warum dein Code bei kleinen Daten gut funktioniert
- …und bei grossen Daten komplett auseinanderfällt
- Immer die Komplexität im Blick behalten – besonders bei **Schleifen** und **Rekursion**


