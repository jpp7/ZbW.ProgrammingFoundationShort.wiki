# Wie gehe ich ein Programmierproblem an?

> **Label:** Kern  
> **Ziel:** Du hast eine einfache Strategie, bevor du mit dem Tippen beginnst.

Viele Programmierprobleme werden schwer, wenn man sofort Code schreibt. Besser ist ein kurzer Denkweg vor dem ersten
`class`, `if` oder `for`.

## 1. Aufgabe in eigenen Worten erklären

Schreibe zuerst einen Satz:

> Das Programm soll ...

Beispiel:

> Das Programm soll mehrere Noten einlesen und den Durchschnitt berechnen.

## 2. Eingaben, Verarbeitung und Ausgabe klären

| Frage                       | Beispiel                         |
|-----------------------------|----------------------------------|
| Welche Daten kommen hinein? | Noten als Zahlen                 |
| Was passiert mit den Daten? | Summe und Durchschnitt berechnen |
| Was kommt heraus?           | Durchschnitt als Zahl            |

## 3. Kleine Beispiele notieren

Bevor du Code schreibst, rechne ein Beispiel von Hand.

```text
Input: 4, 5, 6
Sum: 15
Count: 3
Average: 5
```

Wenn du das Beispiel nicht von Hand erklären kannst, ist der Code meistens noch zu früh.

## 4. Algorithmus als Schritte formulieren

```text
1. Liste für Noten vorbereiten
2. Noten einlesen
3. Summe berechnen
4. Durchschnitt berechnen
5. Ergebnis ausgeben
```

## 5. Erst danach Code schreiben

```csharp
List<double> grades = new List<double> { 4, 5, 6 };
double sum = 0;

foreach (double grade in grades)
{
    sum += grade; // Jede Note wird zur Summe addiert.
}

double average = sum / grades.Count;
Console.WriteLine(average);
```

## 6. Randfälle prüfen

Frage dich:

- Was passiert bei leerer Eingabe?
- Was passiert bei ungültigen Zahlen?
- Was passiert bei sehr kleinen oder sehr grossen Werten?
- Muss ich `null` prüfen?

## 7. Code verbessern

Wenn der Code funktioniert, darfst du ihn schöner machen:

- sprechende englische Namen verwenden
- Wiederholungen entfernen
- Methoden bilden
- Kommentare nur dort setzen, wo sie wirklich helfen

## Merksatz

Erst verstehen, dann strukturieren, dann programmieren, dann verbessern.
