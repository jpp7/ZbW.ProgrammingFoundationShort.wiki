# Stack und Heap in C# – einfach erklärt

> **Label:** Kern / Nachschlagen  
> Diese Seite erklärt Grundlagen, die im Kurs immer wieder vorkommen.

> **Merke:** Stack und Heap sind ein hilfreiches Modell, um Lebensdauer und Referenzen zu verstehen. In echten .NET-
> Programmen entscheidet aber nicht nur der Typ allein, wo Daten liegen.

---

## 1. Stack – der schnelle Stapel

* **Wie ein Tellerstapel**: Oben kommt etwas drauf, zuerst wieder runter.
* Enthält typischerweise **kurzlebige lokale Daten**:
    * Zahlen (`int`, `double`)
    * `struct`‑Werte, wenn sie lokal in einer Methode verwendet werden
    * Methoden‑Infos (Parameter, Rücksprungadresse)
* **Lebt nur so lange** wie die Methode läuft.
* **Sehr schnell**: Wird automatisch aufgeräumt, sobald das Ende der Methode erreicht ist.

```csharp
void Beispiel()
{
    int zahl = 5;   // typischer lokaler Wert
} // 'zahl' ist hier sofort weg
```

---

## 2. Heap – der flexible Haufen

* **Wie eine Spielzeugkiste**: Dinge bleiben liegen, bis niemand sie mehr braucht.
* Enthält **Objekte** (`class`), z. B. `string`, `List<int>`, eigene Klassen.
* Werttypen können ebenfalls Teil eines Heap-Objekts sein, z. B. als Feld in einer Klasse oder als Element in einem
  Array.
* **Lebt länger**: Erst weg, wenn keine Referenz mehr zeigt → **Garbage Collector** räumt auf.
* Etwas **langsamer**: Allokation + spätes Aufräumen.

```csharp
void Beispiel()
{
    var person = new Person(); // Speicher auf dem Heap
    person.Name = "Ada";
} // Referenz verschwindet – GC räumt später auf
```

---

## 3. Schneller Überblick

| Eigenschaft     | Stack                             | Heap                                 |
|-----------------|-----------------------------------|--------------------------------------|
| Speichergrösse  | Klein (≈ 1 MB pro Thread)         | Gross (so viel wie RAM)              |
| Geschwindigkeit | Sehr schnell                      | Langsamer                            |
| Aufräumen       | Sofort beim Verlassen der Methode | Garbage Collector                    |
| Typische Daten  | Kurzlebige lokale Werte           | Objekte, Arrays, Felder von Objekten |

---

## 4. Tipps

* **Vermeide unnötige Objekte** – viele kleine Heap‑Allokationen kosten Zeit.
* **Achte auf Boxing**: `int` → `object` legt eine Kopie auf dem Heap an.
* Nutze Tools wie Visual Studio **Diagnostic Tools** um Allokationen zu prüfen.

---

## 5. Merksatz

> **Stack = oft kurzlebige lokale Daten, Heap = Objekte und Daten mit flexibler Lebensdauer.**
