# Big-O Notation

> **Label:** Vertiefung / Nachschlagen (nicht Kursstoff)  
> **Ziel:** Du kannst grob einschätzen, wie sich die Laufzeit eines Algorithmus mit wachsenden Datenmengen verhält.

Big-O beschreibt, **wie viel langsamer** ein Algorithmus wird, wenn die Eingabemenge wächst. Es geht nicht um exakte Millisekunden, sondern um das Wachstumsverhalten.

---

## 1. Warum ist Laufzeit wichtig?

Ein Programm, das mit 10 Einträgen funktioniert, kann mit 10 Millionen Einträgen unerträglich langsam werden – wenn der Algorithmus schlecht skaliert.

```text
Liste mit 10 Einträgen:   Suche dauert 10 Schritte (linear)
Liste mit 10'000 Einträgen: Suche dauert 10'000 Schritte
Liste mit 1'000'000 Einträgen: Suche dauert 1'000'000 Schritte
```

---

## 2. Die wichtigsten Klassen

| Notation | Name | Beispiel |
|---|---|---|
| **O(1)** | Konstant | Array-Zugriff per Index |
| **O(log n)** | Logarithmisch | Binäre Suche |
| **O(n)** | Linear | Liste durchsuchen |
| **O(n log n)** | Linearithmisch | Mergesort, Quicksort |
| **O(n²)** | Quadratisch | Verschachtelte Schleifen |

### O(1) – Konstant

Egal wie gross die Liste, die Operation braucht immer gleich lang:

```csharp
int first = numbers[0]; // O(1) – direkte Adresse
```

### O(n) – Linear

Je mehr Elemente, desto mehr Schritte:

```csharp
foreach (int number in numbers) // O(n) – jedes Element einmal
{
    Console.WriteLine(number);
}
```

### O(n²) – Quadratisch

Verschachtelte Schleifen über dieselbe Liste:

```csharp
for (int i = 0; i < numbers.Length; i++)       // O(n²) –
{
    for (int j = 0; j < numbers.Length; j++)   // jedes Element mit jedem vergleichen
    {
        Console.WriteLine(numbers[i] + numbers[j]);
    }
}
```

### O(log n) – Logarithmisch

Bei jeder Iteration wird das Problem halbiert (z. B. binäre Suche):

```csharp
// Binäre Suche in sortierter Liste: bei jedem Schritt halbiert sich der Suchbereich
int BinarySearch(int[] sortedArr, int target)
{
    int left = 0, right = sortedArr.Length - 1;
    while (left <= right)
    {
        int mid = left + (right - left) / 2; // kein Integer-Overflow
        if (sortedArr[mid] == target)
        {
            return mid;
        }

        if (sortedArr[mid] < target)
        {
            left = mid + 1;
        }
        else
        {
            right = mid - 1;
        }
    }
    return -1;
}
```

---

## 3. Wachstum im Vergleich (n = Eingabegrösse)

| n | O(1) | O(log n) | O(n) | O(n²) |
|---|---|---|---|---|
| 10 | 1 | ~3 | 10 | 100 |
| 100 | 1 | ~7 | 100 | 10'000 |
| 1'000 | 1 | ~10 | 1'000 | 1'000'000 |
| 1'000'000 | 1 | ~20 | 1'000'000 | 10¹² |

O(n²) explodiert schnell – das ist der Grund, warum verschachtelte Schleifen in grossen Datenmengen teuer sind.

---

## 4. Konstanten werden ignoriert

Big-O ignoriert Konstanten und kleinere Terme, weil bei grossen n nur das dominierende Wachstum zählt:

```text
O(2n)     → O(n)
O(n + 5)  → O(n)
O(n² + n) → O(n²)
```

---

## 5. Praktische Faustregel

- **O(1) oder O(log n):** sehr gut – skaliert problemlos
- **O(n):** akzeptabel – einmal durch die Liste
- **O(n log n):** gut für Sortierungen
- **O(n²):** aufpassen – bei kleinen Listen ok, bei grossen problematisch
- **O(2ⁿ):** vermeiden – wächst explosionsartig

---

## Merksatz

> Big-O sagt nicht, wie schnell dein Code ist – es sagt, wie viel langsamer er wird, wenn die Datenmenge wächst.
