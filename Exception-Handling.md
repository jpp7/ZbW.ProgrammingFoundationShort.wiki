# Exception Handling in C#

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du kannst Fehler zur Laufzeit gezielt abfangen, behandeln und sinnvoll weitergeben.

Exceptions (Ausnahmen) sind Laufzeitfehler, die auftreten, wenn etwas Unerwartetes passiert — zum Beispiel eine
Division durch null, ein ungültiger Index oder eine fehlerhafte Benutzereingabe.

---

## 1. Grundstruktur: `try / catch / finally`

```csharp
try
{
    // Code, der einen Fehler auslösen könnte
    int divisor = 0;              // als Variable – «10 / 0» direkt lehnt schon der Compiler ab (CS0020)
    int result = 10 / divisor;    // Laufzeitfehler: DivideByZeroException
}
catch (DivideByZeroException ex)
{
    // Fehler abfangen und behandeln
    Console.WriteLine($"Fehler: {ex.Message}");
}
finally
{
    // Wird IMMER ausgeführt – egal ob Fehler oder nicht
    Console.WriteLine("Aufräumen erledigt.");
}
```

| Block     | Wann wird er ausgeführt?                         |
|-----------|--------------------------------------------------|
| `try`     | Immer                                            |
| `catch`   | Nur wenn eine Exception geworfen wird            |
| `finally` | Immer – auch wenn `catch` greift oder nicht      |

> `finally` wird typischerweise für Aufräumarbeiten genutzt (Datei schliessen, Verbindung trennen).

---

## 2. Mehrere `catch`-Blöcke

Du kannst verschiedene Exception-Typen unterschiedlich behandeln. Spezifische Typen immer **vor** allgemeinen angeben.

```csharp
try
{
    string? input = Console.ReadLine();
    int number = int.Parse(input!); // kann FormatException werfen
    int result = 100 / number;      // kann DivideByZeroException werfen
    Console.WriteLine(result);
}
catch (FormatException)
{
    Console.WriteLine("Eingabe ist keine gültige Zahl.");
}
catch (DivideByZeroException)
{
    Console.WriteLine("Division durch null ist nicht erlaubt.");
}
catch (Exception ex)
{
    // Fängt alle anderen Exceptions auf
    Console.WriteLine($"Unbekannter Fehler: {ex.Message}");
}
```

> Die Reihenfolge ist entscheidend: spezifischer `catch`-Block zuerst, allgemeiner `Exception`-Block zuletzt.

---

## 3. Exception werfen mit `throw`

Du kannst selbst eine Exception auslösen, wenn eine Bedingung nicht erfüllt ist.

```csharp
public static double Divide(double a, double b)
{
    if (b == 0)
    {
        throw new ArgumentException("Divisor darf nicht null sein.", nameof(b));
    }

    return a / b;
}
```

Aufruf:

```csharp
try
{
    double result = Divide(10, 0);
}
catch (ArgumentException ex)
{
    Console.WriteLine(ex.Message); // "Divisor darf nicht null sein."
}
```

---

## 4. Exception weiterwerfen mit `throw` (re-throw)

Wenn du eine Exception abfängst, sie aber trotzdem weitergeben willst:

```csharp
try
{
    // ...
}
catch (Exception ex)
{
    Console.WriteLine("Fehler protokolliert.");
    throw; // wirft die originale Exception weiter (mit originalem Stack Trace)
}
```

> Schreibe `throw;` (ohne `ex`), um den originalen Stack Trace zu erhalten. `throw ex;` würde ihn zurücksetzen.

---

## 5. Häufige Exception-Typen

| Exception                    | Tritt auf wenn …                                          | Typisches Beispiel                        |
|------------------------------|-----------------------------------------------------------|-------------------------------------------|
| `NullReferenceException`     | Zugriff auf ein Objekt, das `null` ist                    | `string s = null; s.Length`               |
| `IndexOutOfRangeException`   | Array-Index ausserhalb des gültigen Bereichs              | `arr[5]` bei Array der Länge 3            |
| `FormatException`            | Konvertierung schlägt fehl                                | `int.Parse("abc")`                        |
| `DivideByZeroException`      | Division durch null (bei `int`)                           | `10 / divisor` (divisor = 0)              |
| `ArgumentException`          | Ungültiges Argument übergeben                             | Eigener `throw new ArgumentException(…)`  |
| `ArgumentNullException`      | `null` übergeben, obwohl ein Wert erwartet wird           | `ArgumentNullException(nameof(param))`    |
| `InvalidOperationException`  | Operation im aktuellen Zustand nicht erlaubt              | Leere Collection dequeuen                 |
| `OverflowException`          | Zahl übersteigt den Wertebereich                          | `checked { int x = int.MaxValue + 1; }`   |
| `FileNotFoundException`      | Datei nicht gefunden                                      | `File.ReadAllText("nicht-vorhanden.txt")` |

---

## 6. Besser: Exceptions vermeiden statt abfangen

Exceptions sind teuer. Wo möglich, prüfe vorher:

```csharp
// ❌ Exception als Steuerlogik missbrauchen
try
{
    int number = int.Parse(input);
}
catch (FormatException)
{
    number = 0;
}

// ✅ Besser: TryParse verwenden
if (int.TryParse(input, out int number))
{
    Console.WriteLine(number);
}
else
{
    Console.WriteLine("Ungültige Eingabe.");
}
```

---

## 7. Wann sollte man Exceptions einsetzen?

| ✅ Sinnvoll                                              | ❌ Nicht sinnvoll                                   |
|---------------------------------------------------------|-----------------------------------------------------|
| Unerwartete Fehler, die nicht vorhersehbar sind         | Normale Steuerlogik ("User hat falsch eingegeben")  |
| Fehler in tiefen Schichten nach oben weitergeben        | Wenn `TryParse`, `TryGetValue` o.ä. verfügbar sind  |
| Ungültige Argumente in eigenen Methoden abweisen        | Wenn der Fehler immer erwartet wird                 |

---

## Checkliste

- [ ] Ist der `try`-Block so klein wie möglich (nur der Code, der wirklich werfen kann)?
- [ ] Wird der spezifischste `catch`-Typ zuerst angegeben?
- [ ] Gibt es einen `finally`-Block, wenn Ressourcen freigegeben werden müssen?
- [ ] Wird `throw;` statt `throw ex;` verwendet beim Weiterwerfen?
- [ ] Wäre `TryParse` oder eine Vorabprüfung eleganter als ein `try/catch`?

---

## Merksatz

> `try` probiert, `catch` rettet, `finally` räumt auf. Wirf Exceptions nur, wenn wirklich etwas Unerwartetes passiert.
