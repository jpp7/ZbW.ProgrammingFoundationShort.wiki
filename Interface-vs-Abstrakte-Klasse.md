# Interface vs. Abstrakte Klasse

> **Label:** Bonus / Nachschlagen – abstrakte Klassen sind Kursstoff (Block 09), Interfaces nur Bonus
> **Ziel:** Du kannst erklären, was ein Interface ist, was eine abstrakte Klasse ist – und wann du welches verwendest.

Beide sind Werkzeuge, um Verhalten zu beschreiben, ohne es vollständig zu implementieren. Der Unterschied liegt darin,
*wie viel* Implementierung sie mitbringen dürfen und *wie* sie eingesetzt werden.

---

## 1. Was ist ein Interface?

Ein Interface definiert **nur, was** eine Klasse tun soll – nicht **wie**. Es enthält ausschliesslich Signaturen
(Methodennamen, Parameter, Rückgabewert), aber keine Implementierung.

```csharp
public interface IShape
{
    double Area();       // Kein Methodenkörper – nur die Signatur
    double Perimeter();  // Klassen, die IShape implementieren, müssen diese Methoden selbst schreiben
}
```

Eine Klasse, die ein Interface implementiert, **muss alle Methoden umsetzen**:

```csharp
public class Circle : IShape
{
    public double Radius { get; }

    public Circle(double radius)
    {
        Radius = radius;
    }

    public double Area() => Math.PI * Radius * Radius;       // Pflicht: Area implementieren
    public double Perimeter() => 2 * Math.PI * Radius;       // Pflicht: Perimeter implementieren
}

public class Rectangle : IShape
{
    public double Width { get; }
    public double Height { get; }

    public Rectangle(double width, double height)
    {
        Width = width;
        Height = height;
    }

    public double Area() => Width * Height;
    public double Perimeter() => 2 * (Width + Height);
}
```

---

## 2. Was ist eine abstrakte Klasse?

Eine abstrakte Klasse ist **eine Klasse, die nicht direkt instanziiert werden kann**. Sie darf sowohl abstrakte
Methoden (ohne Implementierung) als auch normale Methoden (mit Implementierung) enthalten.

```csharp
public abstract class Animal
{
    public string Name { get; set; }  // Normales Property – geerbt von allen Subklassen

    public void Breathe()             // Normale Methode – einmal definiert, überall verfügbar
    {
        Console.WriteLine($"{Name} atmet.");
    }

    public abstract void MakeSound(); // Abstrakte Methode – jede Subklasse muss sie implementieren
}
```

Abgeleitete Klassen **müssen** alle abstrakten Methoden überschreiben:

```csharp
public class Dog : Animal
{
    public override void MakeSound() => Console.WriteLine("Wuff!");
}

public class Cat : Animal
{
    public override void MakeSound() => Console.WriteLine("Miau!");
}

// Direkte Instanziierung ist nicht möglich:
// var a = new Animal(); // ❌ Compilerfehler – abstrakte Klasse kann nicht instanziiert werden

var dog = new Dog { Name = "Rex" };
dog.Breathe();     // Geerbt von Animal: "Rex atmet."
dog.MakeSound();   // Eigene Implementierung: "Wuff!"
```

---

## 3. Der direkte Vergleich

| Merkmal                       | Interface                      | Abstrakte Klasse              |
|-------------------------------|--------------------------------|-------------------------------|
| Instanziierbar?               | ❌ Nein                         | ❌ Nein                        |
| Felder / Zustand?             | ❌ Nein                         | ✅ Ja                          |
| Konstruktor?                  | ❌ Nein                         | ✅ Ja                          |
| Methoden mit Implementierung? | Nur als `default` (selten)     | ✅ Ja                          |
| Mehrere erlaubt?              | ✅ Ja (Mehrfachimplementierung) | ❌ Nein (nur eine Basisklasse) |
| Beziehung beschreibt...       | **Was** etwas kann (Fähigkeit) | **Was** etwas ist (Identität) |
| Schlüsselwort                 | `interface` / `: IName`        | `abstract class` / `override` |

---

## 4. Entscheidungshilfe

Frage dich: **Beschreibe ich eine Fähigkeit oder eine Identität?**

```
"Kann es fliegen?"      → Interface: IFlyable
"Ist es ein Fahrzeug?"  → Abstrakte Klasse: Vehicle
```

Weitere Leitfragen:

```
Brauche ich gemeinsamen Zustand (Felder)?
├── Ja  → Abstrakte Klasse
└── Nein → Interface möglich

Brauche ich Mehrfachimplementierung (z. B. IFlyable + IDriveable)?
├── Ja  → Interface (Klassen dürfen mehrere implementieren)
└── Nein → Beides möglich

Teilen alle Subklassen gemeinsame Logik?
├── Ja  → Abstrakte Klasse (Logik einmal schreiben)
└── Nein → Interface
```

---

## 5. Beispiel: Beide kombiniert

In der Praxis wird beides oft gemeinsam verwendet:

```csharp
// Interface: Fähigkeit beschreiben
public interface IFlyable
{
    void Fly();
}

// Abstrakte Klasse: Gemeinsame Identität + Zustand
public abstract class Vehicle
{
    public string Name { get; set; }

    public abstract void Move(); // Jedes Fahrzeug bewegt sich anders
}

// Klasse: Beides kombinieren
public class Airplane : Vehicle, IFlyable
{
    public override void Move() => Console.WriteLine($"{Name} rollt auf der Startbahn.");
    public void Fly() => Console.WriteLine($"{Name} hebt ab!");
}

public class Car : Vehicle
{
    public override void Move() => Console.WriteLine($"{Name} fährt auf der Strasse.");
    // IFlyable wird nicht implementiert – Autos können nicht fliegen
}
```

Verwendung mit Polymorphie:

```csharp
var vehicles = new List<Vehicle> { new Airplane { Name = "Boeing 747" }, new Car { Name = "Tesla" } };

foreach (var v in vehicles)
{
    v.Move();                    // Polymorphie über abstrakte Klasse

    if (v is IFlyable flyable)   // Prüfen, ob Fahrzeug fliegen kann
    {
        flyable.Fly();
    }
}

// Ausgabe:
// Boeing 747 rollt auf der Startbahn.
// Boeing 747 hebt ab!
// Tesla fährt auf der Strasse.
```

---

## 6. Häufige Fehler

```csharp
// ❌ Fehler: Interface mit Feldern
public interface IShape
{
    private double _area; // Compilerfehler – Interfaces dürfen keine Felder haben
}

// ❌ Fehler: Zwei Basisklassen
public class Amphibian : Animal, Vehicle // Compilerfehler – C# erlaubt nur eine Basisklasse
{
}

// ✅ Korrekt: Eine Basisklasse, mehrere Interfaces
public class Amphibian : Animal, IFlyable, ISwimmable
{
}
```

---

## 7. Kurzzusammenfassung

| Situation                                   | Empfehlung         |
|---------------------------------------------|--------------------|
| Gemeinsame Fähigkeit (unabhängig von Typ)   | Interface          |
| Gemeinsame Basisimplementierung und Zustand | Abstrakte Klasse   |
| Mehrere "Können" für eine Klasse            | Mehrere Interfaces |
| Klasse erweitern ohne Quellcode             | Interface          |

> **Merksatz:** Interface = **Vertrag** (was kann es?). Abstrakte Klasse = **Vorlage** (was ist es und was haben alle
> gemeinsam?).

## Mehr dazu

- [OOP – Objektorientierte Programmierung](OOP)
- [Namespaces, Vererbung, Kapselung, Polymorphie](CSharp_Namespaces_Vererbung_Kapselung_Polymorphie)
- [Schlüsselwörter für Klassen](CSharp_Schluesselwoerter_fuer_Klassen)
