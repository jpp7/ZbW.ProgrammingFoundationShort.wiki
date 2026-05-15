# Code lesen und verstehen

> **Label:** Kern / Üben  
> **Ziel:** Du kannst fremden oder eigenen Code Schritt für Schritt erklären.

Code lesen ist eine eigene Fähigkeit. Du musst nicht sofort alles verstehen. Beginne mit Struktur, Namen und Datenfluss.

## 1. Überblick gewinnen

Frage zuerst:

- Welche Klassen gibt es?
- Welche Methoden gibt es?
- Wo startet das Programm?
- Welche Daten werden verarbeitet?

## 2. Von oben nach unten lesen

```csharp
int number = 5;
int result = number * 2;

Console.WriteLine(result); // Ausgabe ist 10.
```

Lies jede Zeile als Aussage:

1. `number` bekommt den Wert 5.
2. `result` bekommt den Wert `number * 2`.
3. `result` wird ausgegeben.

## 3. Variablenwerte mitschreiben

Bei Schleifen hilft eine kleine Tabelle.

```csharp
int total = 0;

for (int i = 1; i <= 3; i++)
{
    total += i; // total verändert sich in jedem Durchlauf.
}
```

| Durchlauf | i | total danach |
|-----------|---|--------------|
| 1         | 1 | 1            |
| 2         | 2 | 3            |
| 3         | 3 | 6            |

## 4. Bedingungen als Frage lesen

```csharp
int age = 17;

if (age >= 18)
{
    Console.WriteLine("Adult");
}
else
{
    Console.WriteLine("Minor"); // Diese Ausgabe kommt bei age 17.
}
```

Lies `if (age >= 18)` als: Ist `age` grösser oder gleich 18?

## 5. Methoden getrennt verstehen

```csharp
static bool IsEven(int number)
{
    return number % 2 == 0; // true, wenn kein Rest bleibt.
}
```

Frage bei jeder Methode:

- Was bekommt sie als Parameter?
- Was gibt sie zurück?
- Hat sie Nebenwirkungen, zum Beispiel Konsolenausgabe?

## 6. Mini-Übung

Erkläre diesen Code Zeile für Zeile:

```csharp
int[] numbers = { 3, 7, 2 };
int maximum = numbers[0];

foreach (int number in numbers)
{
    if (number > maximum)
    {
        maximum = number; // Neuer grösster Wert wird gespeichert.
    }
}

Console.WriteLine(maximum);
```

Fragen:

- Warum startet `maximum` mit `numbers[0]`?
- Wie oft läuft die Schleife?
- Welcher Wert wird am Ende ausgegeben?

## Merksatz

Wenn Code unübersichtlich wirkt, verfolge eine Variable nach der anderen.
