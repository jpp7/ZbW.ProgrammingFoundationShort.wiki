# Methoden richtig verwenden

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du kannst Code sinnvoll in Methoden aufteilen und Parameter sowie Rückgabewerte bewusst einsetzen.

Methoden helfen, Code lesbarer, wiederverwendbar und testbarer zu machen. Eine gute Methode hat eine klare Aufgabe.

## Wann ist eine Methode sinnvoll?

Eine Methode lohnt sich, wenn:

- Code mehrfach vorkommt
- ein Schritt einen eigenen Namen verdient
- eine Berechnung getestet werden soll
- `Main` zu lang wird
- du Eingabe, Verarbeitung und Ausgabe trennen willst

## Parameter hinein, Rückgabewert heraus

```csharp
static double CalculateAverage(int firstNumber, int secondNumber)
{
    return (firstNumber + secondNumber) / 2.0; // Methode berechnet nur und gibt das Ergebnis zurück.
}
```

Aufruf:

```csharp
double average = CalculateAverage(4, 6);
Console.WriteLine(average); // Ausgabe passiert ausserhalb der Berechnungsmethode.
```

## Berechnung und Ausgabe trennen

Weniger gut:

```csharp
static void PrintAverage(int firstNumber, int secondNumber)
{
    double average = (firstNumber + secondNumber) / 2.0;
    Console.WriteLine(average); // Methode ist schwerer zu testen, weil sie direkt ausgibt.
}
```

Besser:

```csharp
static double CalculateAverage(int firstNumber, int secondNumber)
{
    return (firstNumber + secondNumber) / 2.0; // Reine Berechnung ohne Konsolenausgabe.
}
```

## Gute Methodennamen

| Weniger gut | Besser             |
|-------------|--------------------|
| `DoStuff`   | `CalculateAverage` |
| `Check`     | `IsValidAge`       |
| `Process`   | `PrintInvoice`     |
| `Run`       | `StartGame`        |

Methodennamen sollen meistens mit einem Verb beginnen.

## Eine Methode, eine Aufgabe

```csharp
static bool IsValidAge(int age)
{
    return age >= 0 && age <= 120; // Methode prüft nur die Gültigkeit.
}
```

Diese Methode liest keine Eingabe und schreibt keine Ausgabe. Dadurch ist sie leichter zu verstehen.

## Typische Fehler

- Methode gibt `void` zurück, obwohl ein Ergebnis gebraucht wird.
- Methode macht Eingabe, Berechnung und Ausgabe gleichzeitig.
- Parameter heissen zu allgemein, zum Beispiel `x` und `y`.
- Methode ist so lang, dass man sie nicht mehr auf einen Blick versteht.

## Mini-Übung

Verbessere diesen Code, indem du eine Methode bildest:

```csharp
int firstNumber = 8;
int secondNumber = 12;
int thirdNumber = 20;

int largestNumber = firstNumber;

if (secondNumber > largestNumber)
{
    largestNumber = secondNumber;
}

if (thirdNumber > largestNumber)
{
    largestNumber = thirdNumber;
}

Console.WriteLine(largestNumber);
```

Ziel:

```csharp
static int FindLargestNumber(int firstNumber, int secondNumber, int thirdNumber)
{
    int largestNumber = firstNumber;

    if (secondNumber > largestNumber)
    {
        largestNumber = secondNumber;
    }

    if (thirdNumber > largestNumber)
    {
        largestNumber = thirdNumber;
    }

    return largestNumber; // Ergebnis wird zurückgegeben statt direkt ausgegeben.
}
```
