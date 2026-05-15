# C# Cheatsheet – Namespaces, Vererbung, Kapselung, Polymorphie

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

## 1. Namespaces

**Idee:**  
Namespaces sind wie Ordnernamen für Code. Sie gruppieren Klassen logisch und verhindern Namenskonflikte.

```csharp
namespace MyApp.Domain
{
    public class Person
    {
        public string FirstName { get; set; }
    }
}

namespace MyApp.Services
{
    public class PersonService
    {
        public void SavePerson(MyApp.Domain.Person person)
        {
            // ...
        }
    }
}
```

Typen verwenden mit `using`:

```csharp
using MyApp.Domain;

namespace MyApp.Services
{
    public class PersonService
    {
        public void SavePerson(Person person)
        {
            // Person kommt aus MyApp.Domain
        }
    }
}
```

**Merkpunkte:**

- Ein Projekt kann viele Namespaces haben.
- Der Namespace muss nicht 1:1 der Ordnerstruktur entsprechen, ist aber oft ähnlich.
- Voll qualifizierter Name: `MyApp.Domain.Person`.

---

## 2. Vererbung

**Idee:**  
Gemeinsame Eigenschaften und Verhalten in eine Basisklasse auslagern. Abgeleitete Klassen erben diese und erweitern /
spezialisieren sie.

```csharp
public class Person
{
    public string FirstName { get; set; }
    public string LastName  { get; set; }

    public void Introduce()
    {
        Console.WriteLine($"Ich heisse {FirstName} {LastName}.");
    }
}

public class Student : Person
{
    public string StudentNumber { get; set; }

    public void Study()
    {
        Console.WriteLine("Ich lerne C#.");
    }
}
```

Verwendung:

```csharp
var student = new Student();
student.FirstName = "Anna";
student.LastName = "Muster";
student.StudentNumber = "S123";

student.Introduce();  // geerbt von Person
student.Study();      // eigene Methode von Student
```

**Merkpunkte:**

- `:` bedeutet „erbt von“ (`Student : Person`).
- Basisklasse so allgemein wie möglich halten.
- Vererbung beschreibt eine **Ist-ein**-Beziehung (Student **ist eine** Person).

---

## 3. Kapselung

**Idee:**  
Innere Daten verstecken und nur über klar definierte Methoden/Properties zugreifen lassen. So kann man Regeln erzwingen.

```csharp
public class BankAccount
{
    private decimal _balance; // intern, von aussen nicht direkt sichtbar

    public decimal Balance
    {
        get { return _balance; }
        private set
        {
            if (value < 0)
            {
                throw new ArgumentException("Kontostand darf nicht negativ sein.");
            }

            _balance = value;
        }
    }

    public void Deposit(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Betrag muss positiv sein.");
        }

        Balance = Balance + amount;
    }

    public void Withdraw(decimal amount)
    {
        if (amount <= 0)
        {
            throw new ArgumentException("Betrag muss positiv sein.");
        }

        Balance = Balance - amount;
    }
}
```

**Merkpunkte:**

- Felder fast immer `private`.
- Zugriff nach aussen über Properties / Methoden.
- Kapselung schützt vor ungültigen Zuständen.

---

## 4. Polymorphie

**Idee:**  
Ein Basistyp, viele konkrete Implementierungen. Der Aufrufcode arbeitet mit dem Basistyp und „das richtige Verhalten“
der abgeleiteten Klassen wird automatisch verwendet.

### 4.1 Polymorphie mit `virtual` / `override`

```csharp
public class Animal
{
    public virtual void MakeSound()
    {
        Console.WriteLine("Unbekanntes Tiergeraeusch");
    }
}

public class Dog : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Wuff");
    }
}

public class Cat : Animal
{
    public override void MakeSound()
    {
        Console.WriteLine("Miau");
    }
}
```

Verwendung:

```csharp
var animals = new List<Animal>();
animals.Add(new Dog());
animals.Add(new Cat());

foreach (Animal animal in animals)
{
    animal.MakeSound(); // ruft je nach Typ Wuff oder Miau
}
```

**Merkpunkte:**

- Basisklasse: Methode mit `virtual`.
- Abgeleitete Klasse: gleiche Signatur mit `override`.
- Entscheid, welche Methode ausgeführt wird, passiert **zur Laufzeit** (Runtime-Polymorphie).

### 4.2 Unterschied: Overloading vs. Overriding

- **Overloading** (Überladung): gleicher Name, andere Parameterliste, in **derselben Klasse**.
- **Overriding** (Überschreiben): gleiche Signatur wie in Basisklasse, mit `override` in **abgeleiteter Klasse**.

Beispiel Overloading:

```csharp
public class Calculator
{
    public int Add(int a, int b)
    {
        return a + b;
    }

    public int Add(int a, int b, int c)
    {
        return a + b + c;
    }
}
```

Beispiel Overriding (siehe `Animal`, `Dog`, `Cat` oben).

---

## 5. Mini-Zusammenfassung

- **Namespace**: logische Gruppierung von Typen (`namespace MyApp.Services`), verhindert Konflikte.
- **Vererbung**: Basisklasse teilt Eigenschaften/Verhalten mit abgeleiteten Klassen (`Student : Person`).
- **Kapselung**: Daten verstecken, Zugriff nur über Properties/Methoden, Regeln einbauen.
- **Polymorphie**: ein Basistyp, viele konkrete Typen, zur Laufzeit wird die passende Implementierung aufgerufen (
  `virtual` / `override`).


