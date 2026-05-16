# enum – Aufzählungstypen in C#

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du kannst `enum` definieren, verwenden und weisst, wann es sinnvoll ist.

Ein `enum` (Aufzählungstyp) ist ein Typ, der eine feste Menge benannter Konstanten definiert. Statt magischer Zahlen
(`0`, `1`, `2`) verwendest du sprechende Namen (`Montag`, `Dienstag`, `Mittwoch`).

---

## 1. Grundsyntax

```csharp
public enum Weekday
{
    Monday,    // = 0
    Tuesday,   // = 1
    Wednesday, // = 2
    Thursday,  // = 3
    Friday,    // = 4
    Saturday,  // = 5
    Sunday     // = 6
}
```

Verwenden:

```csharp
Weekday today = Weekday.Wednesday;
Console.WriteLine(today);        // "Wednesday"
Console.WriteLine((int)today);   // 2
```

---

## 2. Eigene Zahlenwerte

Standardmässig beginnt ein `enum` bei 0. Du kannst die Werte auch selbst festlegen:

```csharp
public enum HttpStatus
{
    Ok          = 200,
    NotFound    = 404,
    ServerError = 500
}
```

```csharp
HttpStatus status = HttpStatus.NotFound;
Console.WriteLine((int)status); // 404
```

---

## 3. Enum in switch verwenden

```csharp
Weekday day = Weekday.Friday;

switch (day)
{
    case Weekday.Saturday:
    case Weekday.Sunday:
        Console.WriteLine("Wochenende!");
        break;
    default:
        Console.WriteLine("Arbeitstag.");
        break;
}
```

Oder mit switch expression (modernes C#):

```csharp
string label = day switch
{
    Weekday.Saturday or Weekday.Sunday => "Wochenende",
    _ => "Arbeitstag"
};
Console.WriteLine(label);
```

---

## 4. Enum aus einem string oder int konvertieren

```csharp
// int → enum
int value = 1;
Weekday day = (Weekday)value;
Console.WriteLine(day); // "Tuesday"

// string → enum (sicher mit TryParse)
if (Enum.TryParse("Friday", out Weekday parsed))
{
    Console.WriteLine(parsed); // "Friday"
}
```

---

## 5. Wann ist `enum` sinnvoll?

| ✅ Gut geeignet                                     | ❌ Weniger geeignet                             |
|----------------------------------------------------|------------------------------------------------|
| Feste, bekannte Menge von Zuständen                | Werte, die sich zur Laufzeit ändern            |
| Zustände einer Maschine (Start, Running, Stopped)  | Sehr grosse Mengen (besser: Datenbank/Liste)   |
| Wochentage, Farben, Richtungen, Prioritäten        | Wenn Text-Beschriftungen wichtiger sind        |
| Statt magischer Zahlen im Code                     |                                                |

---

## 6. Typisches Beispiel: Ampel

```csharp
public enum TrafficLight
{
    Red,
    Yellow,
    Green
}

public static string GetInstruction(TrafficLight light)
{
    return light switch
    {
        TrafficLight.Red    => "Stopp!",
        TrafficLight.Yellow => "Achtung, bald rot.",
        TrafficLight.Green  => "Fahren.",
        _                   => "Unbekannter Zustand."
    };
}

Console.WriteLine(GetInstruction(TrafficLight.Green)); // "Fahren."
```

---

## Merksatz

> `enum` macht Code lesbarer: Statt `if (status == 2)` schreibst du `if (status == TrafficLight.Yellow)`.
