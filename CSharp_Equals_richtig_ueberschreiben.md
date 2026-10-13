# C# – `Equals` richtig überschreiben

> **Label:** Nachschlagen / Vertiefung  
> **Kursmuster zuerst:** Für Block 07 reicht `Equals(object)` + `GetHashCode()` wie im Handout. `IEquatable<T>`,
> `sealed` und Operator-Überladung auf dieser Seite sind freiwillige Varianten.  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Wenn man `Equals` falsch überschreibt, verhält sich der Code unlogisch:  
Objekte sind dann in einer Liste «gleich», aber in einem `Dictionary` plötzlich nicht mehr auffindbar. Das macht keinen
Spass beim Debuggen.

Dieses Dokument zeigt ein **einfaches, sauberes Muster** zum Überschreiben von `Equals` (und `GetHashCode`) in einer
eigenen Klasse.

---

## 1. Wann sollte man `Equals` überschreiben?

Du solltest `Equals` überschreiben, wenn:

- du eine **eigene Klasse** hast (Referenztyp)
- und zwei Instanzen **fachlich gleich** sein sollen, auch wenn es nicht dasselbe Objekt im Speicher ist

Beispiele:

- Zwei `Student`-Objekte mit derselben Matrikelnummer sollen als *gleich* gelten
- Zwei `Money`-Objekte mit demselben Betrag und derselben Währung sollen *gleich* sein

---

## 2. Wichtige Regeln für `Equals`

`Equals` sollte immer:

1. **Reflexiv** sein  
   `a.Equals(a)` ist immer `true`.

2. **Symmetrisch** sein  
   Wenn `a.Equals(b)` `true` ist, dann muss auch `b.Equals(a)` `true` sein.

3. **Transitiv** sein  
   Wenn `a.Equals(b)` und `b.Equals(c)` `true` sind, dann muss auch `a.Equals(c)` `true` sein.

4. **Konsistent** sein  
   Solange sich die Daten im Objekt nicht ändern, muss `Equals` immer das gleiche Ergebnis liefern.

5. **Mit `null` klarkommen**  
   `a.Equals(null)` darf niemals eine Exception werfen. Es muss einfach `false` zurückgeben.

Und ganz wichtig:

> Wenn du `Equals` überschreibst, **musst** du auch `GetHashCode` überschreiben.  
> Sonst havarieren `Dictionary`, `HashSet` & Co.

---

## 3. Einfaches Beispiel: Klasse `Student`

Wir nehmen an:  
Zwei `Student`-Objekte gelten als gleich, **wenn ihre Id gleich ist**.  
Name usw. ist für die Gleichheit egal.

```csharp
using System;

public sealed class Student : IEquatable<Student>
{
    public int Id { get; }
    public string Name { get; }

    public Student(int id, string name)
    {
        Id = id;
        Name = name;
    }

    // ---------------------------------------------------------
    // 1. "Klassische" Equals-Methode von object überschreiben
    // ---------------------------------------------------------
    public override bool Equals(object? obj)
    {
        // Gleiche Referenz? -> sofort true
        // (Beide Variablen zeigen auf dasselbe Objekt im Speicher)
        if (ReferenceEquals(this, obj))
        {
            return true;
        }

        // Vergleiche mit null -> immer false
        if (obj is null)
        {
            return false;
        }

        // Typ prüfen und casten
        if (obj is not Student other)
        {
            return false;
        }

        // Fachlich relevante Felder vergleichen
        // Hier: Zwei Studenten sind gleich, wenn ihre Id gleich ist
        return Id == other.Id;
    }

    // ---------------------------------------------------------
    // 2. Typsichere Equals-Methode aus IEquatable<Student>
    // ---------------------------------------------------------
    public bool Equals(Student? other)
    {
        // Vergleich mit null -> false
        if (other is null)
        {
            return false;
        }

        // Wieder: Fachlich relevante Felder vergleichen
        return Id == other.Id;
    }

    // ---------------------------------------------------------
    // 3. GetHashCode passend zu Equals überschreiben
    // ---------------------------------------------------------
    public override int GetHashCode()
    {
        // Regel: alle Felder, die bei Equals verwendet werden,
        // sollen auch in GetHashCode verwendet werden.
        // Hier reicht die Id.
        return Id.GetHashCode();
    }

    // ---------------------------------------------------------
    // 4. Optional: == und != Operator überschreiben
    // ---------------------------------------------------------
    public static bool operator ==(Student? left, Student? right)
    {
        // static Equals behandelt auch Fälle wie:
        // - beide null
        // - einer null, der andere nicht
        return Equals(left, right);
    }

    public static bool operator !=(Student? left, Student? right)
    {
        return !Equals(left, right);
    }
}
```

---

## 4. Was passiert hier Schritt für Schritt?

### `Equals(object? obj)`

1. `ReferenceEquals(this, obj)`  
   *Wenn beide Variablen auf dasselbe Objekt zeigen*, brauchen wir gar nicht weiter zu prüfen → `true`.

2. `obj is null`  
   Vergleich mit `null` → immer `false`.  
   Kein Absturz, keine Exception. Einfach `false`.

3. `obj is not Student other`
   Nur `Student`-Objekte werden verglichen.
   Beispiel: `Student` ist nie gleich wie `Lehrer`.

4. `return Id == other.Id;`
   Fachliche Regel: Gleiche Id → gleicher Student.

---

## 5. `GetHashCode` – warum überhaupt?

Datenstrukturen wie:

- `Dictionary<TKey, TValue>`
- `HashSet<T>`
- `ConcurrentDictionary<TKey, TValue>`

benutzen intern `GetHashCode`, um Objekte in Buckets einzusortieren.

Regel:

> Wenn `a.Equals(b)` `true` ist, **muss** `a.GetHashCode() == b.GetHashCode()` sein.

Umgekehrt gilt:  
Gleicher Hashcode heisst **nicht automatisch**, dass die Objekte gleich sind.  
Die Datenstruktur prüft dann zur Sicherheit noch einmal `Equals`.

---

## 6. Kurze Checkliste für Schüler:innen

Beim Überschreiben von `Equals`:

- [ ] Überschreibe `public override bool Equals(object? obj)`
- [ ] Mache zuerst einen `ReferenceEquals`-Check
- [ ] Prüfe auf `null`
- [ ] Prüfe den Typ, z. B. mit Pattern Matching (`obj is Student other`)
- [ ] Cast erst *nach* dem Typcheck oder direkt per Pattern Matching
- [ ] Vergleiche nur fachlich relevante Felder
- [ ] Überschreibe **immer** auch `GetHashCode()`
- [ ] Optional: Implementiere `IEquatable<T>` für den Typ
- [ ] Optional: überschreibe `==` und `!=` konsistent zu `Equals`

Hinweis: Wenn die Klasse vererbbar bleiben soll, wird `Equals` anspruchsvoller. Für Einsteigerbeispiele ist `sealed`
oft die sauberste Variante.

Wenn einer dieser Punkte fehlt, ist die Chance hoch, dass das im späteren Code richtig unangenehm werden kann.
