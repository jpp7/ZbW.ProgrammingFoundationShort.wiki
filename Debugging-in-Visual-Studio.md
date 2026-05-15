# Debugging in Visual Studio

> **Label:** Kern / Üben  
> **Ziel:** Du kannst ein Programm Schritt für Schritt untersuchen, statt nur auf Fehlermeldungen zu reagieren.

Debugging bedeutet: Du hältst dein Programm während der Ausführung an und schaust nach, was wirklich passiert. Das ist
oft schneller und zuverlässiger als viele `Console.WriteLine`-Ausgaben.

## Wann lohnt sich Debugging?

- Eine Variable hat einen anderen Wert als erwartet.
- Eine Schleife läuft zu oft oder zu wenig.
- Ein `if`-Block wird nicht ausgeführt.
- Ein Objekt ist `null`.
- Dein Programm stürzt ab, aber du verstehst die Ursache noch nicht.

## Breakpoint setzen

Klicke links neben die Codezeile. Ein roter Punkt erscheint. Wenn das Programm diese Zeile erreicht, hält Visual Studio
an.

```csharp
int total = 0;

for (int number = 1; number <= 5; number++)
{
    total += number; // Breakpoint hier setzen und beobachten, wie total wächst.
}

Console.WriteLine(total);
```

## Wichtige Debugging-Befehle

| Befehl    | Bedeutung                                                    |
|-----------|--------------------------------------------------------------|
| Continue  | Programm weiterlaufen lassen bis zum nächsten Breakpoint.    |
| Step Over | Aktuelle Zeile ausführen, ohne in Methoden hineinzuspringen. |
| Step Into | In eine aufgerufene Methode hineinspringen.                  |
| Step Out  | Aus der aktuellen Methode zurückspringen.                    |
| Stop      | Debugging beenden.                                           |

## Variablen beobachten

Wenn das Programm anhält, kannst du mit der Maus über eine Variable fahren. Visual Studio zeigt dir den aktuellen Wert.

```csharp
string firstName = "Ada";
string lastName = "Lovelace";
string fullName = firstName + " " + lastName; // Mit der Maus über fullName fahren.
```

## Typischer Ablauf

1. Vermutung aufstellen: Wo könnte der Fehler entstehen?
2. Breakpoint kurz vor dieser Stelle setzen.
3. Programm im Debug-Modus starten.
4. Werte von Variablen prüfen.
5. Zeile für Zeile weitergehen.
6. Ursache korrigieren.

## Mini-Übung

Untersuche dieses Programm mit einem Breakpoint in der Schleife:

```csharp
int sum = 0;

for (int i = 1; i < 5; i++)
{
    sum += i; // Beobachte i und sum in jedem Schleifendurchlauf.
}

Console.WriteLine(sum);
```

Fragen:

- Welche Werte nimmt `i` an?
- Warum wird `5` nicht mehr addiert?
- Was musst du ändern, wenn die Summe von 1 bis 5 berechnet werden soll?

## Merksatz

Wenn du nicht weisst, warum dein Programm etwas tut, lasse es nicht schneller laufen. Lasse es langsamer laufen und
schaue genauer hin.
