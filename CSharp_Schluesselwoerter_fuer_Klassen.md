# C# – `private`, `protected`, `internal`, `public`, `abstract` und `sealed`

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Dieses Cheatsheet ist für Einsteiger:innen gedacht und fasst die wichtigsten Schlüsselwörter zur Sichtbarkeit und
Vererbung zusammen.

---

## 1. Übersicht in Worten

- `private`  
  Nur innerhalb **derselben Klasse** sichtbar. Von aussen nicht direkt verwendbar.

- `protected`  
  Sichtbar in **derselben Klasse** und in **abgeleiteten Klassen**.

- `internal`  
  Sichtbar für **alle Klassen im gleichen Projekt/Assembly**.

- `public`  
  Von **überall** sichtbar (auch aus anderen Projekten/Assemblies).

- `abstract`  
  Markiert eine **Basisklasse** oder **Methode**, die **nicht vollständig** ist:
    - Abstrakte Klassen können **nicht direkt** instanziert werden.
    - Abstrakte Methoden haben **keinen Methodenkörper** und **müssen** in abgeleiteten Klassen überschrieben werden.

- `sealed`  
  Bedeutet **„abgedichtet“**:
    - Eine `sealed`-Klasse kann **nicht mehr vererbt** werden.
    - Eine `sealed`-Methode kann **nicht weiter überschrieben** werden.

---

## 2. Kleines Beispiel mit Code

Im Beispiel unten siehst du alle genannten Schlüsselwörter im Einsatz.

```csharp
// Von überall sichtbar (public passt zur Verwendung als Lehrbeispiel)
public abstract class Animal
{
    // Nur innerhalb von Animal sichtbar
    private string _name;

    // In Animal und in abgeleiteten Klassen sichtbar
    protected int Age { get; set; }

    // Von überall sichtbar
    public void SetName(string name)
    {
        _name = name;
    }

    public string GetDescription()
    {
        return $"{_name}, {Age} Jahre alt";
    }

    // Abstrakte Methode: keine Implementierung hier,
    // MUSS in abgeleiteten Klassen überschrieben werden
    public abstract void MakeSound();
}

// Kann von Animal erben, weil Animal NICHT sealed ist
public class Dog : Animal
{
    public Dog(int age)
    {
        Age = age; // `protected` in der Basisklasse, hier zugänglich
        SetName("Hund"); // `public` Methode aus Animal
    }

    // Pflicht: abstrakte Methode überschreiben
    public override void MakeSound()
    {
        Console.WriteLine("Wuff!");
    }
}

// Diese Klasse kann NICHT mehr vererbt werden
public sealed class Cat : Animal
{
    public Cat(int age)
    {
        Age = age;
        SetName("Katze");
    }

    public override void MakeSound()
    {
        Console.WriteLine("Miau!");
    }
}
```

---

## 3. Wichtige Punkte für die Praxis

- **Kapselung**: Felder meist `private` halten und über `public` oder `protected` Properties/Methode steuern.
- **Vererbung planen**:
    - Basistypen oft `abstract` machen, wenn sie nur als „Bauplan“ dienen sollen.
    - Klassen `sealed` machen, wenn sie **nicht erweitert** werden dürfen (z. B. aus Sicherheitsgründen oder um das
      Design stabil zu halten).
- **Sichtbarkeit bewusst wählen**:
    - Standard: lieber **zu wenig** öffnen (`private`/`internal`) als zu viel (`public`).
    - Nur das öffnen, was wirklich von aussen gebraucht wird.
