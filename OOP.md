# OOP – Objektorientierte Programmierung

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du verstehst die vier Säulen der OOP und kannst sie an einem Beispiel erkennen.

OOP heisst, du modellierst Programme als Objekte, die Daten und Verhalten zusammenhalten.
Klassen sind die Baupläne, Objekte die fertigen Dinge daraus.

## Die vier Säulen

### Kapselung

Nur das Nötige nach aussen zeigen, den Rest verstecken. So schützt du Daten vor ungültigen Zuständen.

```csharp
public class BankAccount
{
    private decimal _balance; // von aussen nicht direkt veränderbar

    public decimal Balance => _balance; // nur lesbar

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Betrag muss positiv sein.");
        }

        _balance += amount;
    }
}
```

### Vererbung

Gemeinsames einmal definieren, Spezielles ableiten. Abgeleitete Klassen erben Eigenschaften und Methoden.

```csharp
public class Animal
{
    public string Name { get; set; }

    public void Breathe() => Console.WriteLine("Atmet...");
}

public class Dog : Animal // Dog IST ein Animal
{
    public void Bark() => Console.WriteLine("Wuff!");
}
```

### Polymorphie

Gleiche Nachricht, unterschiedliches Verhalten — je nachdem, welches Objekt dahintersteckt.

```csharp
public class Animal
{
    public virtual void MakeSound() => Console.WriteLine("...");
}

public class Dog : Animal
{
    public override void MakeSound() => Console.WriteLine("Wuff");
}

public class Cat : Animal
{
    public override void MakeSound() => Console.WriteLine("Miau");
}

// Gleicher Code, unterschiedliches Verhalten:
List<Animal> animals = new() { new Dog(), new Cat() };
foreach (var animal in animals)
{
    animal.MakeSound(); // Wuff, dann Miau
}
```

### Abstraktion

Details weglassen, aufs Wesentliche fokussieren. Interfaces und abstrakte Klassen definieren, *was* etwas tun soll — nicht *wie*.

```csharp
public interface IShape
{
    double Area(); // was es tun soll — keine Implementierung
}

public class Circle : IShape
{
    public double Radius { get; }
    public Circle(double radius) => Radius = radius;
    public double Area() => Math.PI * Radius * Radius; // wie es Circle macht
}
```

## Merksatz

> Kapselung = **verstecken**, Vererbung = **wiederverwenden**, Polymorphie = **austauschen**, Abstraktion = **vereinfachen**.

Keine Zauberei, nur Disziplin. Und bitte nicht übertreiben — sonst endet es im Vererbungszoo.

## Mehr Details

Syntax, Zugriffsmodifizierer, Konstruktoren und vollständige Beispiele findest du im Cheatsheet:

- [Klassen und Methoden](CSharp-Klassen-und-Methoden)
- [Sichtbarkeit, Methoden, Properties, Konstruktoren](CSharp_Sichtbarkeit_Methoden_Properties_Konstruktoren)
- [Namespaces, Vererbung, Kapselung, Polymorphie](CSharp_Namespaces_Vererbung_Kapselung_Polymorphie)
