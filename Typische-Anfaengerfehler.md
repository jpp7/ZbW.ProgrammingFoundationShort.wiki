# Typische Anfängerfehler

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du erkennst häufige Fehler schneller und weisst, wonach du suchen musst.

Diese Seite sammelt Fehler, die beim Programmierenlernen sehr normal sind. Wichtig ist nicht, sie nie zu machen. Wichtig
ist, sie schnell zu erkennen.

## `=` statt `==`

`=` weist einen Wert zu. `==` vergleicht zwei Werte.

```csharp
int age = 18;

if (age == 18)
{
    Console.WriteLine("You are exactly 18 years old."); // Vergleich mit ==
}
```

## Off-by-one bei Schleifen

Eine Schleife läuft einmal zu viel oder einmal zu wenig.

```csharp
string[] names = { "Ada", "Grace", "Linus" };

for (int index = 0; index < names.Length; index++)
{
    Console.WriteLine(names[index]); // index muss kleiner als Length bleiben.
}
```

Nicht korrekt wäre `index <= names.Length`, weil der letzte gültige Index `Length - 1` ist.

## Integer-Division

Wenn beide Zahlen `int` sind, wird das Ergebnis ebenfalls als ganze Zahl berechnet.

```csharp
int points = 7;
int maximum = 10;

double percentage = (double)points / maximum * 100; // Cast verhindert Integer-Division.
Console.WriteLine(percentage);
```

## `null` nicht geprüft

Eine Variable kann auf kein Objekt zeigen. Dann führt ein Zugriff zu einem Fehler.

```csharp
string? input = Console.ReadLine();

if (input != null)
{
    Console.WriteLine(input.ToUpper()); // Zugriff erst nach null-Prüfung.
}
```

## `static` falsch eingesetzt

`static` gehört zur Klasse, nicht zu einem einzelnen Objekt. Nutze `static` bewusst, nicht als schnelle Lösung für jeden
Fehler.

```csharp
class Counter
{
    public int Value { get; private set; }

    public void Increase()
    {
        Value++; // Gehört zu diesem konkreten Counter-Objekt.
    }
}
```

## Zu viel Code in `Main`

Wenn `Main` sehr lang wird, ist das Programm schwer zu lesen und zu testen.

```csharp
static double CalculateAverage(int firstNumber, int secondNumber)
{
    return (firstNumber + secondNumber) / 2.0; // Berechnung ist in einer eigenen Methode.
}
```

## Verwechslung von Ausgabe und Rückgabewert

`Console.WriteLine` zeigt etwas an. `return` gibt einen Wert an den aufrufenden Code zurück.

```csharp
static int Add(int firstNumber, int secondNumber)
{
    return firstNumber + secondNumber; // Die Methode liefert ein Ergebnis zurück.
}

int result = Add(3, 4);
Console.WriteLine(result);
```

## Strings vergleichen

Strings mit `==` zu vergleichen funktioniert in C# und prüft den **Inhalt** – aber nur bei Strings. Bei eigenen Klassen vergleicht `==` standardmässig die **Referenz** (Speicheradresse), nicht den Inhalt.

```csharp
string a = "Hallo";
string b = "Hallo";

Console.WriteLine(a == b);      // true – Inhalt gleich (C# optimiert strings)
Console.WriteLine(a.Equals(b)); // true – expliziter Inhaltsvergleich

// Bei eigenen Klassen: == vergleicht Referenz, nicht Inhalt
var p1 = new Person { Name = "Ada" };
var p2 = new Person { Name = "Ada" };
Console.WriteLine(p1 == p2);     // false – zwei verschiedene Objekte
Console.WriteLine(p1.Equals(p2)); // false – ausser Equals ist überschrieben
```

Für eigene Klassen: `Equals` überschreiben oder `record` verwenden, wenn Inhaltsvergleich nötig ist.

## Checkliste bei Fehlern

- Ist die Schleifenbedingung korrekt?
- Stimmt der Index bei Arrays oder Listen?
- Wird ein Wert nur ausgegeben oder wirklich zurückgegeben?
- Kann eine Variable `null` sein?
- Sind Datentypen passend gewählt?
- Ist der Code in kleinere Methoden aufgeteilt?
