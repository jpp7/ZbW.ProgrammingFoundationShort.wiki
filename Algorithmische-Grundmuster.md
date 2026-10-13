# 🧩 Algorithmische Grundmuster

> **Label:** Kern / Vertiefung  
> Diese Seite passt vor allem zu Block 10. Details können über den Kursstoff hinausgehen.

> **Für den Short-Kurs wichtig:** Iteration, Selektion, Suchen und Sortieren grob verstehen.  
> **Freiwillige Vertiefung:** Rekursion, Divide & Conquer, Greedy, dynamische Programmierung, Backtracking, Graphen,
> Sliding Window und Two Pointers.

---

> Das Lego-Set der Informatik.  
> Alles, was du je programmieren wirst, ist irgendeine Kombination dieser Muster.  
> Wenn dir jemand etwas völlig „Neues" verkauft, ist es meistens nur eines davon mit besserem Marketing.

---

## Übersicht

| Muster                                                   | Kernidee                   | Typische Komplexität in Beispielen | Was bedeutet das?                                              |
|----------------------------------------------------------|----------------------------|------------------------------------|----------------------------------------------------------------|
| [Iteration](#-iteration)                                 | Wiederholen                | O(n)                               | n = Anzahl Elemente                                            |
| [Rekursion](#-rekursion)                                 | Selbstaufruf               | O(n) bis O(2ⁿ)                     | abhängig vom Problem – siehe Tabelle im Abschnitt              |
| [Selektion](#-selektion-verzweigung)                     | Entscheiden                | oft O(1)                           | wenn die Bedingung selbst konstant teuer ist                   |
| [Divide & Conquer](#-divide-and-conquer)                 | Teilen & Lösen             | oft O(n log n)                     | z. B. Merge Sort; je nach Problem auch anders                  |
| [Greedy](#-greedy-gierige-algorithmen)                   | Lokal optimal wählen       | häufig O(n) bis O(n log n)         | abhängig davon, ob vorher sortiert werden muss                 |
| [Dynamische Programmierung](#-dynamische-programmierung) | Ergebnisse merken          | O(n²) typisch                      | n Teilprobleme × n mögliche Zustände                           |
| [Backtracking](#-backtracking)                           | Ausprobieren & Zurückgehen | O(bᵈ)                              | b = Verzweigungen pro Schritt, d = maximale Tiefe              |
| [Brute Force](#-brute-force)                             | Alles durchprobieren       | O(n!) schlimmstenfalls             | n! = alle Anordnungen von n Elementen (wächst explosionsartig) |
| [Suchen](#-suchen)                                       | Finden                     | O(1) bis O(n)                      | O(1) mit Hashtable, O(log n) binär, O(n) linear                |
| [Sortieren](#-sortieren)                                 | Ordnen                     | O(n log n) optimal                 | theoretisches Minimum für vergleichsbasiertes Sortieren        |
| [Graph-Algorithmen](#-graph-algorithmen)                 | Netze traversieren         | O(V + E)                           | V = Anzahl Knoten (Vertices), E = Anzahl Kanten (Edges)        |
| [Sliding Window](#-sliding-window)                       | Fenster verschieben        | O(n)                               | n = Länge des Arrays/Strings                                   |
| [Two Pointers](#-two-pointers)                           | Zwei Zeiger                | O(n)                               | n = Länge des Arrays                                           |

---

## 🔁 Iteration

**Wiederhole Schritte, bis eine Bedingung erfüllt ist.**

Das Urgestein. 90% aller Algorithmen haben irgendwo eine Schleife.

```csharp
// for – wenn die Anzahl Durchläufe bekannt ist
for (int i = 0; i < array.Length; i++)
{
    Console.WriteLine(array[i]);
}

// while – wenn die Abbruchbedingung im Voraus unbekannt ist
while (!queue.IsEmpty())
{
    queue.Dequeue();
}

// foreach – wenn man über eine Sammlung iteriert
foreach (var item in liste)
{
    Verarbeite(item);
}
```

### Wann verwenden?

- Jedes Element einer Liste verarbeiten
- Eine Aktion n-mal wiederholen
- Auf ein Ereignis warten

### ⚠️ Häufiger Fehler: Off-by-one

```csharp
// ❌ Index 0..Length-1, aber Schleife läuft bis Length → IndexOutOfRange
for (int i = 0; i <= array.Length; i++) { ... }

// ✅ Korrekt
for (int i = 0; i < array.Length; i++) { ... }
```

---

## 🔀 Selektion (Verzweigung)

**Entscheidet, welchen Weg der Algorithmus nimmt.**

```csharp
// if / else – binäre Entscheidung
if (zahl % 2 == 0)
{
    Console.WriteLine("gerade");
}
else
{
    Console.WriteLine("ungerade");
}

// switch – viele Fälle sauber strukturieren
switch (benutzerEingabe)
{
    case "ja":  Bestätigen(); break;
    case "nein": Abbrechen(); break;
    default:    Wiederholen(); break;
}

// Ternärer Operator – kompakt für simple Fälle
string label = zahl % 2 == 0 ? "gerade" : "ungerade";
```

### Guard Clauses – frühzeitig aussteigen

Besser als tief verschachtelte if-Blöcke:

```csharp
// ❌ Hadouken-Code (jede Zeile rückt weiter ein)
void Verarbeite(string input)
{
    if (input != null)
    {
        if (input.Length > 0)
        {
            if (int.TryParse(input, out int zahl))
            {
                Console.WriteLine(zahl * 2);
            }
        }
    }
}

// ✅ Guard Clauses – fail fast
void Verarbeite(string input)
{
    if (input == null || input.Length == 0)
    {
        return;
    }

    if (!int.TryParse(input, out int zahl))
    {
        return;
    }

    Console.WriteLine(zahl * 2);
}
```

---

## 🔄 Rekursion

**Eine Funktion ruft sich selbst auf – mit einem kleineren Teilproblem.**

Das Konzept, das Studenten am meisten verwirrt und Interviews am meisten liebt.

```csharp
// Fakultät: n! = n × (n-1) × (n-2) × ... × 1
int Fakultaet(int n)
{
    if (n <= 1)
    {
        return 1;           // Abbruchbedingung (Base Case)
    }

    return n * Fakultaet(n - 1);    // Rekursiver Aufruf
}

// Fibonacci (naiv – sehr langsam!)
int Fib(int n)
{
    if (n <= 1)
    {
        return n;
    }

    return Fib(n - 1) + Fib(n - 2);
}
```

### Die zwei Pflichtbestandteile

| Teil                  | Beschreibung         | Fehlt er...              |
|-----------------------|----------------------|--------------------------|
| **Base Case**         | Abbruchbedingung     | → StackOverflowException |
| **Rekursiver Aufruf** | Problem wird kleiner | → Endlosrekursion        |

### Komplexität – abhängig vom Problem

| Beispiel                | Komplexität | Warum                                            |
|-------------------------|-------------|--------------------------------------------------|
| Fakultät `n!`           | O(n)        | ein Aufruf pro Schritt                           |
| Fibonacci (naiv)        | O(2ⁿ)       | zwei Aufrufe pro Schritt → Aufrufbaum explodiert |
| Binäre Suche (rekursiv) | O(log n)    | Problem halbiert sich jedes Mal                  |
| Merge Sort              | O(n log n)  | teilen O(log n) × zusammenführen O(n)            |

> 💡 Faustregel: Wie viele neue Aufrufe erzeugt jeder Aufruf, und wie stark schrumpft das Problem? Ein Aufruf mit
> `n-1` führt oft zu O(n), Halbierung oft zu O(log n), zwei überlappende Aufrufe wie bei naivem Fibonacci oft zu O(2ⁿ).

### Rekursion vs. Iteration

```
Rekursion      Iteration
────────────   ──────────────────
Elegant        Effizienter (kein Call Stack)
Lesbar         Besser für grosse n
Langsamer      Weniger Fehleranfällig
```

> 💡 Jede Rekursion kann in eine Iteration umgewandelt werden – und umgekehrt.  
> Wähle, was lesbarer ist. Bei sehr tiefer Rekursion wähle Iteration (Stack-Limit!).

---

## 🧩 Divide and Conquer

**Teile das Problem. Löse die Teile. Füge sie zusammen.**

```
Problem
├── Teilproblem A
│   ├── Teilproblem A1  → lösen
│   └── Teilproblem A2  → lösen
│   └── kombinieren → Lösung A
└── Teilproblem B
    ├── Teilproblem B1  → lösen
    └── Teilproblem B2  → lösen
    └── kombinieren → Lösung B
└── kombinieren → Gesamtlösung
```

```csharp
// Merge Sort – klassisches Divide & Conquer
int[] MergeSort(int[] arr)
{
    if (arr.Length <= 1)
    {
        return arr;                    // Base Case
    }

    int mitte = arr.Length / 2;
    int[] links  = MergeSort(arr[..mitte]);             // Divide
    int[] rechts = MergeSort(arr[mitte..]);             // Divide

    return Merge(links, rechts);                        // Conquer
}
```

### Wann sinnvoll?

- Problem lässt sich natürlich teilen
- Teilprobleme sind unabhängig voneinander
- Klassiker: Merge Sort, Quick Sort, Binary Search, Fast Fourier Transform

---

## 📦 Greedy (Gierige Algorithmen)

**Triff in jedem Schritt die lokal beste Entscheidung – ohne zurückzuschauen.**

Schnell, einfach, und manchmal komplett falsch.

```csharp
// Münzwechselproblem (funktioniert nur bei bestimmten Münzsystemen korrekt!)
int[] MünzWechsel(int betrag, int[] münzen)
{
    Array.Sort(münzen, (a, b) => b - a);  // absteigend sortieren
    var ergebnis = new List<int>();

    foreach (int münze in münzen)
    {
        while (betrag >= münze)
        {
            ergebnis.Add(münze);
            betrag -= münze;
        }
    }
    return ergebnis.ToArray();
}
```

### Greedy funktioniert – oder auch nicht

| Münzsystem                     | Greedy korrekt?                                        |
|--------------------------------|--------------------------------------------------------|
| Euro (1, 2, 5, 10, 20, 50 Ct.) | ✅ Ja                                                   |
| {1, 3, 4} Cents, Ziel: 6 Ct.   | ❌ Nein (Greedy: 4+1+1=3 Münzen, optimal: 3+3=2 Münzen) |

> 💡 Greedy-Korrektheit muss bewiesen werden – nicht einfach angenommen.

### Weitere Greedy-Algorithmen

- **Dijkstra**: kürzeste Wege (nimm immer den unbesuchten Knoten mit der kleinsten aktuell bekannten Distanz)
- **Huffman-Coding**: optimale Datenkompression
- **Kruskal/Prim**: minimaler Spannbaum

---

## 🧠 Dynamische Programmierung (DP)

**Speichere Teilergebnisse. Berechne jedes Teilproblem nur einmal.**

Der Übergang von O(2ⁿ) zu O(n) durch cleveres Merken.

### Top-Down: Memoization (mit Rekursion)

```csharp
Dictionary<int, long> memo = new();

long Fib(int n)
{
    if (n <= 1)
    {
        return n;
    }

    if (memo.ContainsKey(n))
    {
        return memo[n];   // schon berechnet?
    }

    memo[n] = Fib(n - 1) + Fib(n - 2);
    return memo[n];
}
```

### Bottom-Up: Tabulation (iterativ)

```csharp
long FibDP(int n)
{
    if (n <= 1)
    {
        return n;
    }

    long[] dp = new long[n + 1];
    dp[0] = 0; dp[1] = 1;

    for (int i = 2; i <= n; i++)
    {
        dp[i] = dp[i - 1] + dp[i - 2];
    }

    return dp[n];
}
```

### Wann DP anwenden?

Zwei Erkennungsmerkmale:

1. **Überlappende Teilprobleme** – selbe Berechnungen wiederholen sich
2. **Optimale Teilstruktur** – Gesamtlösung besteht aus optimalen Teillösungen

| Klassisches DP-Problem     | Kernfrage                                   |
|----------------------------|---------------------------------------------|
| Fibonacci                  | Fib(n) = Fib(n-1) + Fib(n-2)                |
| Rucksackproblem            | Maximaler Wert mit begrenztem Gewicht       |
| Longest Common Subsequence | Längste gemeinsame Teilfolge zweier Strings |
| Edit Distance              | Minimale Änderungen von String A zu B       |

### Greedy vs. DP – der häufigste Verwechsler

Das ist die Frage, die in jedem Algorithmen-Interview auftaucht:

|                 | Greedy                                   | Dynamische Programmierung                     |
|-----------------|------------------------------------------|-----------------------------------------------|
| Entscheidung    | **final** – kein Zurück                  | **revidierbar** – Zustände werden gespeichert |
| Blick           | nur lokal (aktueller Schritt)            | global (alle Teilprobleme)                    |
| Geschwindigkeit | schneller                                | langsamer, mehr Speicher                      |
| Korrektheit     | nur bei bestimmten Strukturen garantiert | garantiert optimal (wenn anwendbar)           |
| Beispiel        | Dijkstra, Huffman                        | Fibonacci, Rucksack                           |

> 💡 Faustregel: Kann eine frühe Entscheidung später bereut werden? Dann brauchst du DP, nicht Greedy.

---

## 🔍 Backtracking

**Probiere Lösungen aus. Wenn eine Sackgasse erreicht wird – zurück und anders.**

Systematisches Durchsuchen aller Möglichkeiten, aber mit frühem Abbruch.

```csharp
// N-Queens: Platziere N Damen auf NxN-Schachbrett ohne Bedrohung
bool Löse(int[] damen, int zeile, int n)
{
    if (zeile == n)
    {
        return true;   // alle Damen platziert → fertig
    }

    for (int spalte = 0; spalte < n; spalte++)
    {
        if (IstSicher(damen, zeile, spalte))
        {
            damen[zeile] = spalte;                       // Entscheidung treffen
            if (Löse(damen, zeile + 1, n))
            {
                return true; // weitersuchen
            }

            damen[zeile] = -1;                           // Backtrack – rückgängig machen
        }
    }
    return false;   // keine Lösung in diesem Pfad
}
```

### Backtracking-Schema

```
Entscheidung treffen
  → weitersuchen (rekursiv)
  → Lösung gefunden? → Fertig
  → Sackgasse?       → Entscheidung rückgängig machen (Backtrack)
  → nächste Option versuchen
```

### Typische Anwendungen

- Sudoku-Löser
- N-Queens
- Labyrinth lösen
- Permutationen und Kombinationen generieren
- Constraint-Satisfaction-Probleme

---

## 💪 Brute Force

**Einfach alles ausprobieren.**

Funktioniert immer. Ist halt nur oft absurd langsam.

```csharp
// Passwort-Cracking (nur für 2-stellige PINs 😅)
void BruteForce(string zielHash)
{
    for (int i = 0; i <= 99; i++)
    {
        string versuch = i.ToString("D2");
        if (Hash(versuch) == zielHash)
        {
            Console.WriteLine($"Gefunden: {versuch}");
            return;
        }
    }
}
```

### Brute Force ist manchmal legitim

| Situation                         | Warum Brute Force okay ist      |
|-----------------------------------|---------------------------------|
| Kleine Eingabemengen (n < 20)     | Laufzeit irrelevant             |
| Prototyping / Verifikation        | Einfachere Lösung zum Vergleich |
| Kein besserer Algorithmus bekannt | z.B. manche NP-harte Probleme   |

> 💡 Brute Force ist auch ein gutes Werkzeug zum **Testen**: Vergleiche deine clevere Lösung mit der naiven – bekommen
> beide dasselbe Ergebnis?

### Backtracking vs. Brute Force – was ist der Unterschied?

Beide probieren Möglichkeiten aus. Der Unterschied liegt im **wann sie aufhören**:

|           | Brute Force                                 | Backtracking                                               |
|-----------|---------------------------------------------|------------------------------------------------------------|
| Strategie | Alle Kombinationen generieren, dann filtern | Abbrechen sobald eine Teilentscheidung ungültig wird       |
| Effizienz | O(n!) / O(bⁿ) – alles wird durchprobiert    | Deutlich besser – ganze Äste werden übersprungen (Pruning) |
| Bild      | Blinde Suche im Heuhaufen                   | Suche mit Karte – abgesuchte Bereiche werden markiert      |

```
Brute Force:       Backtracking:
[A,B,C,D,E,F,G]   [A, ...]
 ↓ alle prüfen      ↓ A passt nicht → ganzen Ast überspringen
                    [B, ...]
                     ↓ B passt → weitersuchen
```

> 💡 Backtracking = Brute Force + frühes Abbrechen (Pruning). Ohne Pruning ist es reiner Brute Force.

---

## 🔎 Suchen

### Lineare Suche

**Jedes Element einzeln prüfen.** Funktioniert immer, egal ob sortiert oder nicht.

```csharp
int LineareSuche(int[] arr, int ziel)
{
    for (int i = 0; i < arr.Length; i++)
    {
        if (arr[i] == ziel)
        {
            return i;
        }
    }

    return -1;
}
// Laufzeit: O(n) – im Schnitt die Hälfte, im Worst Case alles
```

### Binäre Suche

**Halbiere den Suchraum bei jedem Schritt.** Voraussetzung: Array ist sortiert.

```csharp
int BinäreSuche(int[] arr, int ziel)
{
    int links = 0, rechts = arr.Length - 1;

    while (links <= rechts)
    {
        int mitte = links + (rechts - links) / 2;   // kein Integer-Overflow

        if (arr[mitte] == ziel)
        {
            return mitte;
        }

        if (arr[mitte] < ziel)
        {
            links  = mitte + 1;
        }
        else
        {
            rechts = mitte - 1;
        }
    }
    return -1;
}
// Laufzeit: O(log n) – bei 1 Million Elementen: max. 20 Vergleiche
```

### Vergleich

|                         | Lineare Suche          | Binäre Suche       |
|-------------------------|------------------------|--------------------|
| Voraussetzung           | keine                  | Array **sortiert** |
| Laufzeit                | O(n)                   | O(log n)           |
| Bei 1'000'000 Elementen | bis 1'000'000 Schritte | bis 20 Schritte    |
| Implementierung         | trivial                | einfach            |

---

## 🔃 Sortieren

Kein Algorithmus wird öfter erklärt und seltener selbst implementiert. Trotzdem muss man sie kennen.

### Bubble Sort – didaktisch, nie produktiv

```csharp
void BubbleSort(int[] arr)
{
    for (int i = 0; i < arr.Length - 1; i++)
    {
        for (int j = 0; j < arr.Length - 1 - i; j++)
        {
            if (arr[j] > arr[j + 1])
            {
                (arr[j], arr[j + 1]) = (arr[j + 1], arr[j]);
            }
        }
    }
}
// O(n²) – wird im Unterricht gezeigt und danach nie wieder verwendet
```

### Insertion Sort – gut für kleine oder fast-sortierte Listen

```csharp
void InsertionSort(int[] arr)
{
    for (int i = 1; i < arr.Length; i++)
    {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key)
        {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}
// O(n²) worst case, O(n) wenn fast sortiert
```

### Merge Sort – stabil, garantiert O(n log n)

```csharp
int[] MergeSort(int[] arr)
{
    if (arr.Length <= 1)
    {
        return arr;
    }

    int mid = arr.Length / 2;
    int[] links  = MergeSort(arr[..mid]);
    int[] rechts = MergeSort(arr[mid..]);
    return Merge(links, rechts);
}

int[] Merge(int[] l, int[] r)
{
    var result = new int[l.Length + r.Length];
    int i = 0, j = 0, k = 0;
    while (i < l.Length && j < r.Length)
    {
        result[k++] = l[i] <= r[j] ? l[i++] : r[j++];
    }

    while (i < l.Length)
    {
        result[k++] = l[i++];
    }

    while (j < r.Length)
    {
        result[k++] = r[j++];
    }

    return result;
}
```

### Quick Sort – schnell in der Praxis, O(n²) im Worst Case

```csharp
void QuickSort(int[] arr, int lo, int hi)
{
    if (lo >= hi)
    {
        return;
    }

    int p = Partition(arr, lo, hi);
    QuickSort(arr, lo, p - 1);
    QuickSort(arr, p + 1, hi);
}
```

### Vergleichstabelle

| Algorithmus    | Best       | Average    | Worst      | Stabil? | Speicher |
|----------------|------------|------------|------------|---------|----------|
| Bubble Sort    | O(n)       | O(n²)      | O(n²)      | ✅       | O(1)     |
| Insertion Sort | O(n)       | O(n²)      | O(n²)      | ✅       | O(1)     |
| Merge Sort     | O(n log n) | O(n log n) | O(n log n) | ✅       | O(n)     |
| Quick Sort     | O(n log n) | O(n log n) | O(n²)      | ❌       | O(log n) |

> 💡 In der Praxis: `Array.Sort()` in C# verwendet **Introsort** – eine Hybridlösung aus Quick Sort, Heap Sort und
> Insertion Sort. Du musst das selten selbst bauen.

---

## 🌐 Graph-Algorithmen

Graphen sind überall: Navigationssysteme, soziale Netzwerke, Dependency-Trees, Routing.

```
Graph = Knoten (Vertices) + Kanten (Edges)
```

### Gerichtet vs. Ungerichtet

|             | Ungerichtet                  | Gerichtet (Digraph)                   |
|-------------|------------------------------|---------------------------------------|
| Kanten      | bidirektional (A ↔ B)        | einseitig (A → B)                     |
| Beispiel    | Strassennetz, Freundschaften | Abhängigkeiten, Weblinks, Git-History |
| Darstellung | `A -- B`                     | `A → B`                               |

> 💡 Wenn jemand fragt „mein Graph hat Pfeile – was jetzt?": Gerichteter Graph. BFS/DFS funktionieren gleich, aber Kanten
> werden nur in Pfeilrichtung traversiert.

### BFS – Breitensuche (Breadth-First Search)

**Erkunde alle Nachbarn, dann deren Nachbarn.** Findet den kürzesten Weg (in ungewichteten Graphen).

```csharp
void BFS(Dictionary<int, List<int>> graph, int start)
{
    var besucht = new HashSet<int>();
    var queue   = new Queue<int>();

    queue.Enqueue(start);
    besucht.Add(start);

    while (queue.Count > 0)
    {
        int knoten = queue.Dequeue();
        Console.WriteLine(knoten);

        foreach (int nachbar in graph[knoten])
        {
            if (besucht.Add(nachbar))   // Add gibt false zurück wenn schon drin
            {
                queue.Enqueue(nachbar);
            }
        }
    }
}
// Laufzeit: O(V + E) – V = Vertices, E = Edges
```

### DFS – Tiefensuche (Depth-First Search)

**Gehe so tief wie möglich, bevor du zurückgehst.**

```csharp
void DFS(Dictionary<int, List<int>> graph, int knoten, HashSet<int> besucht)
{
    if (!besucht.Add(knoten))
    {
        return;
    }

    Console.WriteLine(knoten);

    foreach (int nachbar in graph[knoten])
    {
        DFS(graph, nachbar, besucht);
    }
}
```

### BFS vs. DFS

|                      | BFS                        | DFS                                   |
|----------------------|----------------------------|---------------------------------------|
| Datenstruktur        | Queue (FIFO)               | Stack / Rekursion                     |
| Findet kürzesten Weg | ✅ (ungewichtet)            | ❌                                     |
| Speicherverbrauch    | O(Breite)                  | O(Tiefe)                              |
| Gut für              | Kürzeste Wege, Level-Order | Zusammenhang, Topologische Sortierung |

### Dijkstra – kürzeste Wege in gewichteten Graphen

```csharp
// Greedy-Ansatz: immer den unbesuchten Knoten mit kleinster Distanz nehmen
Dictionary<int, int> Dijkstra(Dictionary<int, List<(int, int)>> graph, int start)
{
    var distanz = graph.Keys.ToDictionary(k => k, _ => int.MaxValue);
    var pq      = new PriorityQueue<int, int>();

    distanz[start] = 0;
    pq.Enqueue(start, 0);

    while (pq.Count > 0)
    {
        int u = pq.Dequeue();
        foreach (var (v, gewicht) in graph[u])
        {
            int neueDistanz = distanz[u] + gewicht;
            if (neueDistanz < distanz[v])
            {
                distanz[v] = neueDistanz;
                pq.Enqueue(v, neueDistanz);
            }
        }
    }
    return distanz;
}
// Laufzeit: O((V + E) log V) mit Priority Queue
```

> ⚠️ Dijkstra funktioniert nur mit **nicht-negativen** Kantengewichten.  
> Bei negativen Gewichten: **Bellman-Ford** verwenden.

### Topologische Sortierung – Reihenfolge bei Abhängigkeiten

Nur für **gerichtete, azyklische Graphen (DAG)**. Beantwortet: „In welcher Reihenfolge muss ich die Schritte ausführen?"

Anwendungen: Build-Systeme, Modulabhängigkeiten, Aufgabenplanung.

```csharp
// Kahn's Algorithmus – BFS-basiert
List<int> TopSort(Dictionary<int, List<int>> graph, int[] inDegree)
{
    var queue  = new Queue<int>(inDegree.Select((d, i) => (d, i))
                                        .Where(x => x.d == 0).Select(x => x.i));
    var result = new List<int>();

    while (queue.Count > 0)
    {
        int u = queue.Dequeue();
        result.Add(u);
        foreach (int v in graph[u])
        {
            if (--inDegree[v] == 0)
            {
                queue.Enqueue(v);
            }
        }
    }
    return result;  // enthält nicht alle Knoten? → Zyklus gefunden
}
```

---

## 🪟 Sliding Window

**Verarbeite einen „Ausschnitt" (Fenster) der Daten und verschiebe ihn schrittweise.**

Elegant und effizient für Substring/Subarray-Probleme.

```csharp
// Maximale Summe eines Teilarrays der Länge k
int MaxSummeSubarray(int[] arr, int k)
{
    int festerSum = arr[..k].Sum();    // erstes Fenster
    int maxSum = festerSum;

    for (int i = k; i < arr.Length; i++)
    {
        festerSum += arr[i] - arr[i - k];   // neues Element rein, altes raus
        maxSum = Math.Max(maxSum, festerSum);
    }
    return maxSum;
}
// O(n) statt O(n·k) mit naivem Ansatz
```

**Dynamisches Fenster** (variable Grösse):

```csharp
// Längster Teilstring ohne doppelte Zeichen
int LängerUniqSubstring(string s)
{
    var gesehen = new HashSet<char>();
    int links = 0, max = 0;

    for (int rechts = 0; rechts < s.Length; rechts++)
    {
        while (gesehen.Contains(s[rechts]))
        {
            gesehen.Remove(s[links++]);    // Fenster schrumpfen
        }

        gesehen.Add(s[rechts]);
        max = Math.Max(max, rechts - links + 1);
    }
    return max;
}
```

---

## 👆 Two Pointers

**Zwei Zeiger, die sich aufeinander zu- oder voneinander wegbewegen.**

Oft O(n) statt O(n²) durch cleveres Zusammenarbeiten der Zeiger.

```csharp
// Prüfe, ob ein Array ein bestimmtes Paar mit Zielsumme enthält (sortiertes Array)
bool HatPaar(int[] arr, int ziel)
{
    int links = 0, rechts = arr.Length - 1;

    while (links < rechts)
    {
        int summe = arr[links] + arr[rechts];
        if (summe == ziel)
        {
            return true;
        }

        if (summe < ziel)
        {
            links++;
        }
        else
        {
            rechts--;
        }
    }
    return false;
}
// O(n) statt O(n²) mit doppelter Schleife
```

```csharp
// Palindrom prüfen
bool IstPalindrom(string s)
{
    int links = 0, rechts = s.Length - 1;
    while (links < rechts)
    {
        if (s[links++] != s[rechts--])
        {
            return false;
        }
    }
    return true;
}
```

---

## 🗺️ Wann welches Muster?

```
Problem erkannt?
│
├── Liste/Array durchsuchen?
│   ├── Sortiert?         → Binäre Suche
│   ├── Unsortiert?       → Lineare Suche
│   ├── Teilarray-Frage?  → Sliding Window
│   └── Paarsuche?        → Two Pointers
│
├── Optimierungsproblem?
│   ├── Teillösungen überlappen sich? → Dynamische Programmierung
│   ├── Lokal optimal reicht?          → Greedy
│   └── Alle Möglichkeiten nötig?     → Backtracking / Brute Force
│
├── Problem teilbar in unabhängige Teile? → Divide & Conquer
│
├── Netzwerk / Beziehungen?
│   ├── Kürzester Weg (ungewichtet)?  → BFS
│   ├── Kürzester Weg (gewichtet)?    → Dijkstra
│   └── Zusammenhang / Zyklen?        → DFS
│
└── Nichts passt?
    └── Brute Force als Startpunkt – dann optimieren
```

---

## 🧪 Mini-Übungen – Muster erkennen

Beim nächsten Mal, bevor du codierst: Welches Muster passt?

| Aufgabe                                       | Muster                  | Warum                                         |
|-----------------------------------------------|-------------------------|-----------------------------------------------|
| Maximum in einem Array finden                 | Iteration               | einmal durchlaufen, Wert merken               |
| Prüfen ob ein String ein Palindrom ist        | Two Pointers            | von aussen nach innen vergleichen             |
| Alle Permutationen einer Liste ausgeben       | Backtracking            | Entscheidungen treffen & zurückgehen          |
| Kürzester Weg in einem Labyrinth              | BFS                     | alle Wege gleichzeitig expandieren            |
| Optimale Münzzahl für einen Betrag (Euro)     | Greedy                  | lokal optimal = global optimal (beim Euro)    |
| Optimale Münzzahl für einen Betrag (beliebig) | DP                      | Greedy kann versagen, alle Teilprobleme lösen |
| Liste sortieren (produktiv)                   | `Array.Sort()`          | Introsort, bereits optimiert                  |
| Wort in sortierter Wortliste suchen           | Binäre Suche            | log n statt n                                 |
| Abhängigkeiten in Build-System auflösen       | Topologische Sortierung | gerichteter azyklischer Graph                 |
| Fibonacci(40) berechnen                       | DP (Memoization)        | naiv wäre O(2⁴⁰) ≈ 1 Billion Operationen      |
| Zwei Zahlen in sortiertem Array mit Summe X   | Two Pointers            | O(n) statt O(n²)                              |
| Längster Substring ohne Wiederholungen        | Sliding Window          | Fenstergrösse dynamisch anpassen              |

---

## 🔗 Verwandte Seiten

- [Big-O Notation](Big-O-Notation) – Laufzeitkomplexität der Muster verstehen
- [Datenstrukturen-Überblick](Datenstrukturen-Ueberblick) – welche Struktur für welches Muster
- [Vom Problem zum Algorithmus](Vom-Problem-zum-Algorithmus) – der Weg von der Aufgabe zur Lösung
