# Übungen zu Block 01 bis 10

> **Label:** Üben  
> **Ziel:** Kleine Aufgaben zum Wiederholen, ohne gleich ein grosses Projekt bauen zu müssen.

Die Übungen sind bewusst kurz. Löse sie zuerst ohne perfekte Architektur. Danach kannst du den Code verbessern.

## Block 01: Variablen, Datentypen, Operatoren

1. Speichere Name, Alter und Körpergrösse in passenden Variablen und gib einen Satz aus.
2. Berechne aus Preis und Mehrwertsteuer den Gesamtpreis.
3. Wandle eine Temperatur von Celsius nach Fahrenheit um.

```csharp
string name = "Ada";
int age = 28;
double heightInMeters = 1.68;

Console.WriteLine($"{name} ist {age} Jahre alt und {heightInMeters} m gross."); // Ausgabe mit String-Interpolation.
```

## Block 02: Kontrollstrukturen

1. Prüfe, ob eine Zahl positiv, negativ oder null ist.
2. Prüfe, ob eine Person volljährig ist.
3. Schreibe ein kleines Menü mit `switch`.

## Block 03: Schleifen, Random, Fehler

1. Gib alle Zahlen von 1 bis 20 aus.
2. Würfle so lange, bis eine 6 erscheint.
3. Zähle, wie viele Versuche nötig waren.

```csharp
Random random = new Random();
int diceRoll;
int attempts = 0;

do
{
    diceRoll = random.Next(1, 7);
    attempts++;
} while (diceRoll != 6);

Console.WriteLine($"Nach {attempts} Würfen kam die 6."); // do-while passt, weil mindestens einmal gewürfelt wird.
```

## Block 04: Arrays und Methoden

1. Speichere fünf Namen in einem Array und gib sie aus.
2. Schreibe eine Methode, die den grössten Wert in einem Array findet.
3. Schreibe eine Methode, die den Durchschnitt berechnet.

## Block 05: Collections und Methoden-Vertiefung

1. Speichere Aufgaben in einer `List<string>`.
2. Füge Aufgaben hinzu und entferne eine Aufgabe.
3. Suche alle Aufgaben, die ein bestimmtes Wort enthalten.

## Block 06: Klassen und Objekte

1. Erstelle eine Klasse `Person` mit Name und Alter.
2. Erstelle mehrere Personenobjekte.
3. Schreibe eine Methode `Introduce`, die einen Satz zurückgibt.

```csharp
class Person
{
    public string Name { get; set; }
    public int Age { get; set; }

    public string Introduce()
    {
        return $"Hallo, ich bin {Name} und {Age} Jahre alt."; // Methode liefert Text zurück.
    }
}
```

## Block 07: Referenzen, Vergleiche, null

1. Vergleiche zwei Strings mit `==`.
2. Vergleiche zwei Objekte mit `Equals`.
3. Prüfe eine Benutzereingabe auf `null` oder leeren Text.

## Block 08: Statische Elemente

1. Erstelle eine Klasse mit einer statischen Hilfsmethode.
2. Zähle mit einer statischen Eigenschaft, wie viele Objekte erstellt wurden.
3. Überlege: Gehört dieser Wert zur Klasse oder zum Objekt?

## Block 09: Vererbung

1. Erstelle eine Basisklasse `Vehicle`.
2. Erstelle `Car` und `Bike`, die davon erben.
3. Überschreibe eine Methode `Describe`.

## Block 10: Algorithmen und Datenstrukturen

1. Plane eine Methode `string GetShippingCost(decimal orderValue)` (unter 50 CHF: 7.90, ab 50 CHF: gratis,
   negativ: ungültig) zuerst in Worten und als Flowchart, dann mit TODO-Kommentaren.
2. Setze die TODOs um und teste typische Werte **und Grenzwerte** (`-0.01`, `0`, `49.99`, `50`).
3. Wähle für ein Mini-Problem die passende Datenstruktur (`List<T>`, `Dictionary<K,V>`, `Stack<T>`) und begründe in
   einem Satz.

## Selbstkorrektur

Nach jeder Übung:

- Ist der Code lesbar?
- Haben Variablen englische Namen?
- Gibt es Methoden mit klarer Aufgabe?
- Kann ich erklären, was jede Schleife macht?
- Habe ich Randfälle getestet?
