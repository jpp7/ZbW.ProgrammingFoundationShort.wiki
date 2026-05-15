# C# Terminology Cheat Sheet

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.


> **So nutzt du diese Seite:** Suche gezielt nach einem Begriff. Diese Seite ist kein Lesetext und muss nicht auswendig
> gelernt werden.

**English ↔ Deutsch | Course reference**

---

## Core Rule

> **Data lives in fields and properties.**  
> **Primary behaviour lives in methods.**  
> **Attributes are metadata.**

---

## Terminology Overview

| English            | Deutsch                 | Erklärung                                                       | Microsoft Docs (EN)                                                                                                                                                | Microsoft Docs (DE)                                                                                                                                                     |
|--------------------|-------------------------|-----------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Variable           | Variable                | Allgemeiner Speicherplatz                                       | [Variables (C# spec)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/variables)                                         | [Variablen (C#-Spezifikation)](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/language-specification/variables)                                     |
| Local Variable     | Lokale Variable         | Variable innerhalb einer Methode                                | [Declaration statements (local variables)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations)                             | [Deklarationsanweisungen (lokale Variablen)](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/statements/declarations)                                |
| Field              | Feld                    | Variable auf Klassenebene                                       | [Fields (C# Programming Guide)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/fields)                                      | [Felder (C#-Programmierhandbuch)](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/fields)                                         |
| Instance Field     | Instanzfeld             | Feld, das zu einem Objekt gehört                                | [Fields](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/fields)                                                             | [Felder](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/fields)                                                                  |
| Static Field       | Statisches Feld         | Feld, das zur Klasse gehört                                     | [Static classes and static members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) | [Statische Klassen und statische Member](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) |
| Property           | Property / Eigenschaft  | Kontrollierter Zugriff auf Daten (inkl. Validierung/Berechnung) | [Properties](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties)                                                     | [Properties](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/properties)                                                          |
| Method             | Methode                 | Enthält Verhalten / Logik                                       | [Methods](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)                                                           | [Methoden](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/methods)                                                               |
| Parameter          | Parameter               | Variable in der Methodensignatur                                | [Methods (parameters)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)                                              | [Methoden (Parameter)](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/methods)                                                   |
| Argument           | Argument                | Konkreter Wert beim Methodenaufruf                              | [Methods (arguments)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)                                               | [Methoden (Argumente)](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/methods)                                                   |
| Attribute          | Attribut                | Metadaten (`[]`)                                                | [Attributes](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/attributes)                                                                | [Attribute](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/concepts/attributes)                                                                      |
| Class              | Klasse                  | Bauplan für Objekte                                             | [Classes](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/classes)                                                           | [Klassen](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/classes)                                                                |
| Object / Instance  | Objekt / Instanz        | Konkrete Ausprägung einer Klasse                                | [Objects (OOP fundamentals)](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/objects)                                                 | [Objekte (OOP-Grundlagen)](https://learn.microsoft.com/de-de/dotnet/csharp/fundamentals/object-oriented/objects)                                                        |
| Reference          | Referenz                | Verweis auf ein Objekt im Speicher                              | [Reference types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types)                                                     | [Referenztypen](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/keywords/reference-types)                                                            |
| Value Type         | Werttyp                 | Speichert den Wert direkt (z. B. `int`)                         | [Value types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/value-types)                                                        | [Werttypen](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/builtin-types/value-types)                                                               |
| Reference Type     | Referenztyp             | Speichert eine Referenz (z. B. Klassen)                         | [Reference types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/reference-types)                                                     | [Referenztypen](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/keywords/reference-types)                                                            |
| Class Member       | Klassenmitglied         | Sammelbegriff für Felder/Properties/Methoden                    | [Members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/members)                                                           | [Member](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/members)                                                                 |
| Constructor        | Konstruktor             | Spezialmethode zur Initialisierung eines Objekts                | [Constructors](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors)                                                 | [Konstruktoren](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/constructors)                                                     |
| Access Modifier    | Zugriffsmodifizierer    | Steuert Sichtbarkeit (`public`, `private`, …)                   | [Access modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)                                         | [Zugriffsmodifizierer](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)                                          |
| Static Member      | Statisches Mitglied     | Gehört zur Klasse, nicht zur Instanz                            | [Static classes and static members](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) | [Statische Klassen und statische Member](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) |
| Read-only Field    | Schreibgeschütztes Feld | Feld, das nur einmal gesetzt werden darf (`readonly`)           | [`readonly` keyword](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/readonly)                                                         | [`readonly` (Schlüsselwort)](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/keywords/readonly)                                                      |
| Constant           | Konstante               | Unveränderlicher Wert (`const`)                                 | [`const` keyword](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const)                                                               | [`const` (Schlüsselwort)](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/keywords/const)                                                            |
| Enum               | Enumeration             | Aufzählung benannter konstanter Werte                           | [enum (built-in types)](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum)                                                     | [enum (integrierte Typen)](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/builtin-types/enum)                                                       |
| Interface          | Schnittstelle           | Vertrag für Klassen ohne Implementierung                        | [Interfaces](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/interfaces)                                                                         | [Schnittstellen](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/interfaces)                                                                          |
| Inheritance        | Vererbung               | Klasse übernimmt Members einer Basisklasse                      | [Inheritance](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)                                                            | [Vererbung](https://learn.microsoft.com/de-de/dotnet/csharp/fundamentals/object-oriented/inheritance)                                                                   |
| Base Class         | Basisklasse             | Klasse, von der geerbt wird                                     | [Inheritance](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)                                                            | [Vererbung](https://learn.microsoft.com/de-de/dotnet/csharp/fundamentals/object-oriented/inheritance)                                                                   |
| Derived Class      | Abgeleitete Klasse      | Klasse, die von einer Basisklasse erbt                          | [Inheritance](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/inheritance)                                                            | [Vererbung](https://learn.microsoft.com/de-de/dotnet/csharp/fundamentals/object-oriented/inheritance)                                                                   |
| Method Overloading | Methodenüberladung      | Mehrere Methoden mit gleichem Namen                             | [Methods (overloading)](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/methods)                                             | [Methoden (Überladung)](https://learn.microsoft.com/de-de/dotnet/csharp/programming-guide/classes-and-structs/methods)                                                  |
| Method Override    | Methodenüberschreibung  | Ersetzen einer geerbten Methode                                 | [`override` keyword](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)                                                         | [`override` (Schlüsselwort)](https://learn.microsoft.com/de-de/dotnet/csharp/language-reference/keywords/override)                                                      |

---

## Wichtige Klarstellungen

### ❌ Klassenvariable

- Kein offizieller C#-Begriff
- Mehrdeutig und unpräzise

### ✅ Verwenden

- **Field**
- **Instance Field**
- **Static Field**

---

### Parameter ≠ Argument

- **Parameter**: Variable in der Methodendefinition
- **Argument**: Konkreter Wert beim Methodenaufruf

---

## Code-Beispiele

### Local Variable vs Field

```csharp
class Person
{
    private int age; // Instance Field

    void Birthday()
    {
        int years = 1; // Local Variable
        age += years;  // Zugriff auf Instance Field
    }
}
```

---

### Instance Field vs Static Field

```csharp
class Counter
{
    public int instanceCount;      // Instance Field
    public static int totalCount;  // Static Field
}
```

---

### Property vs Field

```csharp
class Person
{
    private int age;               // Instance Field (Speicher)
    public int Age                 // Property (Zugriff + Validierung)
    {
        get { return age; }
        set { age = value < 0 ? 0 : value; }
    }
}
```

---

### Parameter vs Argument

```csharp
class Printer
{
    void Print(string text) // Parameter
    {
        Console.WriteLine(text);
    }

    void Test()
    {
        Print("Hallo"); // Argument
    }
}
```

---

### Value Type vs Reference Type

```csharp
int a = 10;
int b = a;
b = 20;
// a bleibt 10 (Wertkopie)

Person p1 = new Person();
Person p2 = p1;
p2.Age = 30;
// p1 und p2 zeigen auf dasselbe Objekt
```

---

### Attribute (nicht verwechseln!)

```csharp
[Serializable] // Attribut = Metadaten
class Person
{
}
```

---

## Was gehört wohin?

| Konzept   | Speichert Daten | Enthält Logik                |
|-----------|-----------------|------------------------------|
| Field     | ✔               | ✘                            |
| Property  | ✔               | ✔ (Validierung / Berechnung) |
| Method    | ✘               | ✔                            |
| Attribute | ✘               | ✘                            |

---

## Merksätze

- Nicht jedes Feld ist `static`
- Properties sind keine Variablen
- Parameter ≠ Argument
- Attribute sind keine Daten
- Methoden speichern keinen Zustand

---



