# 🧠 Vom Problem zum Algorithmus

> **Label:** Kern / Vertiefung  
> Diese Seite passt vor allem zu Block 10. Details können über den Kursstoff hinausgehen.

---

## 🍕 Alles beginnt mit einer Pizza

Stell dir vor, du erklärst jemandem telefonisch wie man eine Pizza macht.

Du kannst nicht zeigen. Du kannst nur beschreiben.

```
1. Teig ausrollen
2. Sauce draufstreichen
3. Käse drauf
4. Bei 220°C, 15 Minuten backen
```

Glückwunsch – du hast gerade einen **Algorithmus** geschrieben.

> **Algorithmus** = Eine Schritt-für-Schritt-Anleitung, die so präzise ist,  
> dass sie jemand anderes (oder ein Computer) blind ausführen kann.

---

## ✅ Eigenschaften eines Algorithmus

Ein echter Algorithmus muss drei Bedingungen erfüllen:

| Eigenschaft          | Bedeutung                                                                                                 |
|----------------------|-----------------------------------------------------------------------------------------------------------|
| **Determiniertheit** | Bei gleichen Eingabewerten kommt immer dasselbe Ergebnis heraus                                           |
| **Determinismus**    | Die Abfolge der Anweisungen ist eindeutig – bei gleichen Eingaben werden die gleichen Schritte ausgeführt |
| **Terminierung**     | Der Algorithmus muss bei jeder Eingabe irgendwann enden – keine Endlosschleifen                           |

> 💡 **Merksatz:**  
> Determiniertheit = gleiches **Ergebnis**  
> Determinismus = gleicher **Weg**  
> Terminierung = er **endet** immer

### Gegenbeispiel: fehlende Terminierung

```csharp
// ⚠️ Kein echter Algorithmus – terminiert nie
while (true)
    pizza.Backen();
```

```csharp
// ✅ Korrekt – hat eine Abbruchbedingung
while (!pizza.KaeseIstGoldbraun())
    pizza.Backen();
```

---

## 📦 Wo kommen die Daten hin? → Datenstrukturen

Bevor du kochst, brauchst du Behälter:

- Schüssel für den Teig
- Topf für die Sauce
- Blech für die Pizza

Im Computer heissen diese Behälter **Datenstrukturen**.

| Datenstruktur     | Analogie      | Eigenschaft                |
|-------------------|---------------|----------------------------|
| `List<T>`         | Einkaufsliste | Geordnet, alles erlaubt    |
| `Stack<T>`        | Tellerstapel  | Letztes rein = erstes raus |
| `Queue<T>`        | Warteschlange | Erstes rein = erstes raus  |
| `HashSet<T>`      | Gästeliste    | Jeder Name nur einmal      |
| `Dictionary<K,V>` | Telefonbuch   | Name → Nummer              |

> 💡 **Merksatz:**  
> Datenstruktur = **wo** du etwas lagerst  
> Algorithmus = **was** du damit machst

---

## ⚡ Warum das wichtig ist – ein krasses Beispiel

Gleicher Code, andere Datenstruktur – **600x Unterschied**:

```csharp
// 🐢 Mit List → > 30 Sekunden  |  O(n)
var ipsSeen = new List<string>();
if (!ipsSeen.Contains(ip))   // Durchsucht jedes Mal die GANZE Liste
    ipsSeen.Add(ip);

// 🚀 Mit HashSet → ≈ 0.05 Sekunden  |  O(1)
var ipsSeen = new HashSet<string>();
if (!ipsSeen.Contains(ip))   // Direkter Zugriff, egal wie gross
    ipsSeen.Add(ip);
```

| Datenstruktur | Operation  | O-Notation | Bedeutung                                  |
|---------------|------------|------------|--------------------------------------------|
| `List<T>`     | `Contains` | **O(n)**   | Aufwand wächst linear mit der Listengrösse |
| `HashSet<T>`  | `Contains` | **O(1)**   | Konstanter Aufwand, egal wie gross         |

> **O(n)** bei 50'000 Einträgen = 50'000 Vergleiche  
> **O(1)** bei 50'000 Einträgen = 1 Zugriff

**Warum?**

```
List:     [IP1] [IP2] [IP3] ... [IP50000]  ← jedes Mal von vorne suchen
HashSet:   IP → Hash → direkter Speicherort ← sofort gefunden
```

> Die Wahl der Datenstruktur **verändert alles**.

---

## 🧱 Die 7 Bausteine eines Algorithmus

Jeder Algorithmus – egal wie komplex – besteht nur aus diesen 7 Teilen:

### 1. Elementare Operation

Der kleinste unteilbare Schritt.

```csharp
int x = 5;
```

### 2. Sequenz – nacheinander

```
Teig ausrollen → Sauce drauf → Käse drauf
```

```csharp
TeigAusrollen();
SauceAuftragen();
KaeseDrauf();
```

### 3. Bedingung – nur wenn...

```
Wenn Käse zu wenig → mehr Käse drauf
```

```csharp
if (pizza.KaeseMenge < 200)
    pizza.KaeseDrauf(200);
```

### 4. Schleife – solange bis...

```
Backen bis der Käse goldbraun ist
```

```csharp
while (!pizza.KaeseIstGoldbraun())
    pizza.Backen();
```

### 5. Unterprogramm – auslagern

```
Sauce nach Rezept auf Seite 42 zubereiten
```

```csharp
void BereiteSauce() { ... }
BereiteSauce(); // Aufruf
```

### 6. Rekursion – sich selbst aufrufen

```
Schneide die Pizza in Stücke.
Falls ein Stück noch zu gross → wieder schneiden.
```

```csharp
void Schneide(Pizzastueck s)
{
    if (s.Groesse <= 10) return;     // ← Abbruchbedingung! Immer nötig!
    foreach (var teil in s.Halbieren())
        Schneide(teil);
}
```

### 7. Parallelität – gleichzeitig

```
Ich rolle den Teig, du bereitest die Sauce
```

```csharp
Task.Run(() => TeigAusrollen());
Task.Run(() => SauceVorbereiten());
```

---

## 🛠️ Wie entwickle ich einen Algorithmus?

### Die Methode: Schrittweises Verfeinern

**Grundfrage:**
> „Wie würde ich das lösen, wenn *ich* der Computer wäre?"

**Nicht:** Welche Sprache nutze ich?  
**Sondern:** Was tue ich, Schritt für Schritt?

### Der Prozess in 4 Phasen:

```
┌─────────────────────────────────────┐
│  1. SCHNITTSTELLE                   │
│     Was rein? Was raus?             │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│  2. GROB MODELLIEREN                │
│     Ablauf skizzieren (Papier!)     │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│  3. OPTIMIEREN                      │
│     Wiederholungen → Schleifen      │
│     Ähnliches → zusammenfassen      │
└──────────────┬──────────────────────┘
               │
┌──────────────▼──────────────────────┐
│  4. UNKLARES KLÄREN                 │
│     ToDo-Liste: Was weiss ich noch  │
│     nicht wie man es umsetzt?       │
└──────────────┬──────────────────────┘
               │
        Alles klar? → Code schreiben
        Noch unklar? → zurück zu 3.
```

---

## 📝 Durchgespieltes Beispiel

### Die Aufgabe

> Lies eine Ganzzahl ein. Gib die Ziffern **aufsteigend sortiert** aus.  
> **0 und 5** werden nie ausgegeben.

```
Input:  450576231
Output: 1 2 3 4 6 7
```

---

### Phase 1 – Schnittstelle

|                  |                        |
|------------------|------------------------|
| **Eingabe**      | Eine Ganzzahl          |
| **Verarbeitung** | Sortieren, 0+5 filtern |
| **Ausgabe**      | Ziffern ausgeben       |

---

### Phase 2 – Grob modellieren

*Wie würdest du das von Hand machen?*

```
Schreibe Zahl auf ein Blatt
Suche die 1 → schreibe sie auf falls vorhanden
Suche die 2 → schreibe sie auf falls vorhanden
Suche die 3 → ...
...bis 9
```

---

### Phase 3 – Optimieren

Das ist eine **Schleife**! Und 0+5 überspringen ist eine **Bedingung**:

```
AktuelleZiffer = 1

WIEDERHOLE:
  Falls AktuelleZiffer == 5 → überspringen
  Gehe durch alle Ziffern der Eingabe
    Falls Ziffer == AktuelleZiffer → ausgeben
  AktuelleZiffer + 1
BIS AktuelleZiffer > 9
```

---

### Phase 4 – Unklares klären

| Frage                      | Antwort                    |
|----------------------------|----------------------------|
| Wie Zahl einlesen?         | `Console.ReadLine()`       |
| Was ist eine "Stelle"?     | Eine Variable              |
| Wie Ziffer aus Zahl holen? | Durch den String iterieren |
| Wie ausgeben?              | `Console.Write()`          |

---

### ✅ Fertiger Code

```csharp
Console.Write("Zahl eingeben: ");
string eingabe = Console.ReadLine() ?? string.Empty; // null-sicher: leerer String als Fallback

for (int gesuchteZiffer = 1; gesuchteZiffer <= 9; gesuchteZiffer++)
{
    // Schleife startet bei 1 → 0 wird automatisch ausgeschlossen
    if (gesuchteZiffer == 5) continue; // 5 überspringen

    foreach (char zeichen in eingabe)
    {
        int ziffer = zeichen - '0';
        if (ziffer == gesuchteZiffer)
            Console.Write(ziffer + " ");
    }
}
```

**Was passiert bei `450576231`?**

| Runde | Sucht | Findet   | Ausgabe |
|-------|-------|----------|---------|
| 1     | `1`   | ja       | `1`     |
| 2     | `2`   | ja       | `2`     |
| 3     | `3`   | ja       | `3`     |
| 4     | `4`   | ja       | `4`     |
| 5     | `5`   | *(skip)* | –       |
| 6     | `6`   | ja       | `6`     |
| 7     | `7`   | ja       | `7`     |
| 8     | `8`   | nein     | –       |
| 9     | `9`   | nein     | –       |

**Ergebnis: `1 2 3 4 6 7`** ✅

---

## 🔑 Die 3 goldenen Regeln

> **1. Erst denken, dann tippen.**  
> Algorithmus auf Papier, bevor du den Editor öffnest.

> **2. Die Datenstruktur entscheidet über die Performance.**  
> `List` vs. `HashSet` kann den Unterschied zwischen 30s und 0.05s machen.

> **3. Schrittweise verfeinern.**  
> Kein Algorithmus entsteht auf Anhieb perfekt. Iterieren ist normal.

---
