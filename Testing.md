# Testing

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.

Alle Aufgaben werden über **Unit Tests mit MSTest** geprüft.

## Struktur

- Für jedes Modul gibt es einen Ordner unter `ZbW.PF.Tests`.
- Testdateien folgen dem Muster `TaskXXTests.cs`.
- Jeder Test ist mit `[TestClass]` und `[TestMethod]` ausgezeichnet.

## AAA-Prinzip

1. **Arrange** – Eingaben vorbereiten
2. **Act** – Methode aufrufen
3. **Assert** – Ergebnis überprüfen

## Einfaches Beispiel

Das AAA-Muster in seiner klarsten Form — ohne Ablenkung durch Kommentare:

```csharp
[TestClass]
public class CalculatorTests
{
    [TestMethod]
    public void Add_ShouldReturnSum_WhenGivenTwoNumbers()
    {
        // Arrange
        var calculator = new Calculator();

        // Act
        int result = calculator.Add(3, 4);

        // Assert
        Assert.AreEqual(7, result);
    }
}
```

## Namenskonvention für Tests

Ein guter Testname beschreibt: **Was** wird getestet, **unter welchen Bedingungen**, und **was wird erwartet**.

```
Add_ShouldReturnSum_WhenGivenTwoNumbers
│    │              │
│    │              └─ Bedingung (When...)
│    └─ Erwartetes Verhalten (Should...)
└─ Methode unter Test
```

## Vollständiges Beispiel mit TestContext

Für Kursprojekte, die `TestContext` und XML-Dokumentation erfordern:

```csharp
namespace ZbW.ProgrammingFoundationShort.Common.Tests.SampleModule
{
    using Common.SampleModule;

    [TestClass]
    public sealed class CalculatorTests
    {
        public TestContext? TestContext { get; set; }

        [TestMethod]
        [TestCategory("SampleModul")]
        public void Add_ShouldReturnSum_Success()
        {
            // Arrange
            Calculator calculator = new Calculator();
            var a = 3;
            var b = 4;

            // Act
            var result = calculator.Add(a, b);

            // Assert
            Assert.AreEqual(7, result);

            TestContext?.WriteLine($"Eingabe: {a}, {b} | Ergebnis: {result}");
        }
    }
}
```
