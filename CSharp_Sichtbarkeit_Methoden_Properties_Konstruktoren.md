# C# Cheatsheet – Sichtbarkeiten, Methoden, Properties, Konstruktoren

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

## 1. Zugriffsmodifizierer (Sichtbarkeit)

| Modifizierer         | Sichtbar für …                                               |
|----------------------|--------------------------------------------------------------|
| `private`            | Nur innerhalb der gleichen Klasse                            |
| `protected`          | Klasse **und** abgeleitete Klassen                           |
| `internal`           | Alle Klassen im **gleichen Projekt/Assembly**                |
| `public`             | Überall                                                      |
| `protected internal` | Im gleichen Projekt **oder** in abgeleiteten Klassen         |
| `private protected`  | Nur in der Klasse **und** in abgeleiteten Klassen im Projekt |

**Beispiel in einer Klasse:**

```csharp
public class Example
{
    private int _privateField;
    protected int _protectedField;
    internal int _internalField;
    public int PublicField;

    protected internal int _protectedInternalField;
    private protected int _privateProtectedField;
}
```

---

## 2. Methoden

### 2.1 Methoden ohne Rückgabewert (`void`)

```csharp
public class Calculator
{
    // Nur in dieser Klasse sichtbar
    private void Reset()
    {
        // ...
    }

    // In dieser Klasse und abgeleiteten Klassen
    protected void Log(string message)
    {
        // ...
    }

    // Im ganzen Projekt sichtbar
    internal void ClearCache()
    {
        // ...
    }

    // Überall sichtbar
    public void PrintResult()
    {
        // ...
    }
}
```

### 2.2 Parameter: normal, `ref`, `out`

```csharp
public class MathHelper
{
    // Wertparameter (Kopie)
    public void AddOne(int value)
    {
        value = value + 1;
        // aussen ändert sich nichts
    }

    // ref: Variable muss vorher initialisiert sein, wird verändert
    public void AddOneRef(ref int value)
    {
        value = value + 1;
        // aussen sieht man die Änderung
    }

    // out: Variable MUSS in der Methode gesetzt werden
    public void ParseOrDefault(string text, out int number)
    {
        if (!int.TryParse(text, out number))
        {
            number = 0;
        }
    }
}
```

### 2.3 Methodenüberladung (Overloading)

Gleicher Methodenname, **unterschiedliche Parameterliste**.

```csharp
public class Printer
{
    public void Print()
    {
        Console.WriteLine("Standardausgabe");
    }

    public void Print(string message)
    {
        Console.WriteLine(message);
    }

    public void Print(string message, int repeatCount)
    {
        for (int i = 0; i < repeatCount; i++)
        {
            Console.WriteLine(message);
        }
    }
}
```

**Regel:**  
Überladung unterscheidet sich durch:

- Anzahl Parameter
- Typen der Parameter
- Reihenfolge der Parameter

Rückgabetyp **alleine** reicht nicht für eine Überladung.

---

### 2.4 Methoden mit Rückgabewert

Statt `void` kann eine Methode einen Wert zurückgeben, z.B. `int`, `string`, `bool` usw.

```csharp
public class Statistics
{
    // Gibt eine Summe zurück
    public int Add(int a, int b)
    {
        int result = a + b;
        return result; // Nach return ist die Methode fertig
    }

    // Liefert true/false
    public bool IsAdult(int age)
    {
        return age >= 18;
    }

    // Liefert einen zusammengesetzten String
    public string GetFullName(string firstName, string lastName)
    {
        return $"{firstName} {lastName}";
    }
}
```

**Wichtig:**

- Der Rückgabetyp steht **vor** dem Methodennamen.
- Jeder Ausführungspfad einer Methode mit Rückgabewert muss mit `return <Wert>` enden.
- `return;` ohne Wert geht nur bei `void`-Methoden.

---

### 2.5 Methodenparameter mit Standardwerten & `params`

**Standardwerte (optionale Parameter):**  
Wenn beim Aufruf kein Wert übergeben wird, wird der Standardwert verwendet.

```csharp
public class MessageHelper
{
    // default values für Parameter
    public void ShowMessage(string text = "Hallo", int repeatCount = 1)
    {
        for (int i = 0; i < repeatCount; i++)
        {
            Console.WriteLine(text);
        }
    }

    // Beispiel-Aufrufe:
    // ShowMessage();                   // "Hallo" 1x
    // ShowMessage("Hi");               // "Hi" 1x
    // ShowMessage("Hi", 3);            // "Hi" 3x
}
```

**`params`-Parameter:**  
Mit `params` kann eine Methode eine variable Anzahl von Argumenten entgegennehmen.

```csharp
public class SumHelper
{
    // Nimmt beliebig viele int-Werte entgegen
    public int Sum(params int[] values)
    {
        int total = 0;

        for (int i = 0; i < values.Length; i++)
        {
            total = total + values[i];
        }

        return total;
    }

    // Beispiel-Aufrufe:
    // int a = Sum(1, 2);              // a = 3
    // int b = Sum(1, 2, 3, 4, 5);     // b = 15
    // int c = Sum();                  // c = 0 (leeres Array)
}
```

**Kombination aus normalen und `params`-Parametern:**

```csharp
public class TagBuilder
{
    // first ist Pflicht, weitere Werte sind optional
    public string BuildTags(string first, params string[] more)
    {
        string result = first;

        for (int i = 0; i < more.Length; i++)
        {
            result = result + ", " + more[i];
        }

        return result;
    }

    // BuildTags("C#");                         // "C#"
    // BuildTags("C#", "OOP", "WinForms");      // "C#, OOP, WinForms"
}
```

---

### 2.6 Rekursive Methoden (Methode ruft sich selbst auf)

Rekursion = eine Methode ruft **sich selbst** auf.  
Wichtig sind immer zwei Dinge:

1. **Abbruchbedingung** (Basisfall)
2. **Rekursiver Aufruf** (Problem wird kleiner)

#### Beispiel 1: Fakultät `n!` (1 · 2 · 3 · … · n)

```csharp
public class MathRecursion
{
    public int Factorial(int n)
    {
        // 1) Abbruchbedingung
        if (n < 0)
        {
            throw new ArgumentException("n darf nicht negativ sein.");
        }

        if (n == 0 || n == 1)
        {
            return 1;
        }

        // 2) Rekursiver Aufruf mit kleinerem Problem
        return n * Factorial(n - 1);
    }
}
```

#### Beispiel 2: Rekursiver Countdown (void)

```csharp
public class CountdownHelper
{
    public void Countdown(int value)
    {
        if (value < 0)
        {
            return; // Abbruch
        }

        Console.WriteLine(value);

        // Rekursiver Aufruf mit kleinerem Wert
        Countdown(value - 1);
    }
}
```

#### Beispiel 3: Rekursive Summe eines Arrays (Rückgabewert)

```csharp
public class RecursiveSumHelper
{
    public int SumArray(int[] values)
    {
        return SumArrayInternal(values, 0);
    }

    private int SumArrayInternal(int[] values, int index)
    {
        // Abbruch: Index ist ausserhalb des Arrays
        if (index >= values.Length)
        {
            return 0;
        }

        // Wert an aktueller Position + Summe der restlichen Werte
        return values[index] + SumArrayInternal(values, index + 1);
    }
}
```

---

## 3. Properties mit unterschiedlichen Sichtbarkeiten

### 3.1 Auto-Properties (Standard)

```csharp
public class Person
{
    // Voll öffentlich lesbar + schreibbar
    public string FirstName { get; set; }

    // Öffentlich lesbar, aber nur intern setzbar
    public string LastName { get; private set; }

    // Öffentlich lesbar, aber nur im Projekt setzbar
    public int Age { get; internal set; }

    // Nur intern lesbar, öffentlich setzbar (ungewöhnlich, aber möglich)
    public string DebugInfo { private get; set; }
}
```

### 3.2 Property mit Backing-Field

```csharp
public class Account
{
    private decimal _balance;

    // Öffentlich lesbar, aber nur über Logik setzbar
    public decimal Balance
    {
        get { return _balance; }
        private set
        {
            if (value < 0)
            {
                throw new ArgumentException("Balance darf nicht negativ sein.");
            }

            _balance = value;
        }
    }

    public Account()
    {
        _balance = 0m;
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Betrag muss positiv sein.");
        }

        Balance = Balance + amount;
    }
}
```

---

## 4. Konstruktoren & Überladung

### 4.1 Einfache Konstruktoren mit Sichtbarkeit

```csharp
public class User
{
    public string Name { get; }
    public int Age { get; }

    // Öffentlicher Standard-Konstruktor
    public User()
    {
        Name = "Unbekannt";
        Age = 0;
    }

    // Öffentlicher überladener Konstruktor
    public User(string name)
    {
        Name = name;
        Age = 0;
    }

    // Öffentlicher überladener Konstruktor
    public User(string name, int age)
    {
        Name = name;
        Age = age;
    }

    // Nur im gleichen Projekt instanzierbar
    internal User(int age)
    {
        Name = "Intern";
        Age = age;
    }

    // Nur innerhalb der Klasse (z.B. für Factory-Methoden)
    private User(string name, bool systemUser)
    {
        Name = name;
        Age = -1;
    }
}
```

### 4.2 Konstruktoren mit Verkettung (`: this(...)`)

```csharp
public class Point
{
    public int X { get; }
    public int Y { get; }

    // Basis-Konstruktor
    public Point(int x, int y)
    {
        X = x;
        Y = y;
    }

    // Standardwert (0, 0) – ruft den anderen Konstruktor auf
    public Point() : this(0, 0)
    {
    }

    // Nur X setzen, Y = 0
    public Point(int x) : this(x, 0)
    {
    }
}
```

---

## 5. Mini-Zusammenfassung

- `private`: nur in dieser Klasse
- `protected`: Klasse + Unterklassen
- `internal`: im gleichen Projekt
- `public`: überall

- Methoden:
    - `void` → kein Rückgabewert
    - Rückgabewert (`int`, `string`, `bool`, …) → `return <Wert>` zwingend
    - `ref` → rein & raus, muss initialisiert sein
    - `out` → nur raus, muss in der Methode gesetzt werden
    - Standardwerte: `void Foo(int x = 0)`
    - `params` für variable Anzahl Argumente
    - Überladung → gleicher Name, andere Parameterliste
    - Rekursive Methoden → brauchen eine klare Abbruchbedingung

- Properties:
    - `get` / `set` können unterschiedliche Sichtbarkeit haben
    - Auto-Property vs. Property mit Backing-Field

- Konstruktoren:
    - heissen wie die Klasse, kein Rückgabetyp
    - können überladen werden
    - verkettbar mit `: this(...)`


