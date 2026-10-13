# Vom Problem zum Algorithmus

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du kannst ein Problem in lösbare Schritte zerlegen und daraus einen Algorithmus formulieren.

Ein Algorithmus ist eine endliche Folge von eindeutigen Schritten, die ein Problem lösen. Bevor du Code schreibst, hilft es, den Algorithmus zuerst in Worten zu formulieren.

---

## 1. Problemanalyse: Was genau soll gelöst werden?

Stelle dir diese Fragen:

- Was sind die **Eingaben**? (Was weiss ich?)
- Was ist die **Ausgabe**? (Was will ich wissen?)
- Gibt es **Randfälle**? (Leere Liste, Nullwert, negative Zahl?)

**Beispiel:** Finde die grösste Zahl in einer Liste.

```text
Eingabe:  Eine Liste von ganzen Zahlen, z. B. [3, 7, 2, 9, 1]
Ausgabe:  Die grösste Zahl (9)
Randfälle: Leere Liste? Liste mit nur einem Element?
```

---

## 2. Algorithmus in Schritten formulieren

Schreibe den Lösungsweg in einfacher Sprache (Pseudocode), bevor du C# schreibst:

```text
1. Setze "maximum" auf das erste Element der Liste.
2. Gehe durch alle weiteren Elemente:
   - Ist das aktuelle Element grösser als "maximum"?
   - Wenn ja: setze "maximum" auf das aktuelle Element.
3. Gib "maximum" zurück.
```

---

## 3. Vom Pseudocode zum C#-Code

```csharp
public static int FindMaximum(List<int> numbers)
{
    if (numbers.Count == 0)
    {
        throw new ArgumentException("Die Liste darf nicht leer sein.");
    }

    int maximum = numbers[0]; // Schritt 1

    foreach (int number in numbers) // Schritt 2
    {
        if (number > maximum)
        {
            maximum = number;
        }
    }

    return maximum; // Schritt 3
}
```

---

## 4. Häufige Algorithmus-Muster

### Suchen (Linear Search)

Gehe jedes Element durch, bis du das gesuchte findest:

```csharp
public static int LinearSearch(int[] arr, int target)
{
    for (int i = 0; i < arr.Length; i++)
    {
        if (arr[i] == target)
        {
            return i; // Index gefunden
        }
    }
    return -1; // nicht gefunden
}
```

Laufzeit: O(n) – im schlimmsten Fall jedes Element prüfen.

### Sortieren (Bubble Sort – zum Lernen)

Vergleiche Nachbarpaare und tausche, wenn nötig:

```csharp
public static void BubbleSort(int[] arr)
{
    for (int i = 0; i < arr.Length - 1; i++)
    {
        for (int j = 0; j < arr.Length - 1 - i; j++)
        {
            if (arr[j] > arr[j + 1])
            {
                // Tauschen
                int temp = arr[j];
                arr[j]   = arr[j + 1];
                arr[j + 1] = temp;
            }
        }
    }
}
```

Laufzeit: O(n²) – für grosse Listen langsam. In der Praxis: `Array.Sort()` verwenden.

### Akkumulation (Summe, Durchschnitt)

Gehe durch alle Elemente und sammle ein Ergebnis auf:

```csharp
public static double CalculateAverage(List<double> values)
{
    if (values.Count == 0)
    {
        return 0;
    }

    double sum = 0;
    foreach (double value in values)
    {
        sum += value;
    }

    return sum / values.Count;
}
```

### Filtern

Behalte nur Elemente, die eine Bedingung erfüllen:

```csharp
public static List<int> FilterPositive(List<int> numbers)
{
    var result = new List<int>();
    foreach (int number in numbers)
    {
        if (number > 0)
        {
            result.Add(number);
        }
    }
    return result;
}
// Mit LINQ: numbers.Where(n => n > 0).ToList()
```

---

## 5. Randfälle nicht vergessen

Nach dem Schreiben eines Algorithmus immer prüfen:

| Randfalltyp | Beispiel |
|---|---|
| Leere Eingabe | Leere Liste, leerer String |
| Einzelnes Element | Liste mit genau einem Eintrag |
| Negativwerte | Zahlen kleiner als 0 |
| Null-Referenz | Variable die `null` sein kann |
| Grenzwerte | Maximum int-Wert, Index 0 oder Length-1 |

---

## 6. Testen des Algorithmus

Schreibe für jeden Randfalltyp einen Test (oder prüfe von Hand mit einem Beispiel):

```text
FindMaximum([3, 7, 2]) → 7        ✅
FindMaximum([5])       → 5        ✅
FindMaximum([])        → Exception ✅
FindMaximum([-1, -5])  → -1       ✅
```

---

## Merksatz

> Erst verstehen (Was?), dann planen (Wie?), dann programmieren (Code), dann testen (Stimmt's?).
