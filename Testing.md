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

## Beispiel

```csharp
namespace ZbW.ProgrammingFoundationShort.Common.Tests.SampleModule
{
  using Common.SampleModule;

  /// <summary>
  ///   Diese Klasse enthält Unit-Tests für die <c>Calculator</c>-Klasse.
  /// </summary>
  /// <remarks>
  ///   Mit den Tests in dieser Klasse wird sichergestellt, dass die Berechnungslogik
  ///   der Methoden der Klasse <c>Calculator</c> korrekt implementiert ist. Die Tests
  ///   überprüfen verschiedene Szenarien und Eingabewerte, um die Korrektheit und
  ///   Zuverlässigkeit der Ergebnisse zu gewährleisten.
  /// </remarks>
  /// <exception cref="AssertFailedException">
  ///   Wird ausgelöst, wenn die Ergebnisse der getesteten Methoden von den erwarteten
  ///   Werten abweichen.
  /// </exception>
  [TestClass]
  public sealed class CalculatorTests
  {
    /// <summary>
    ///   Ruft den aktuellen <c>TestContext</c> ab oder legt diesen fest,
    ///   der während der Ausführung von Unit-Tests relevante Informationen bereitstellt.
    /// </summary>
    /// <remarks>
    ///   Der <c>TestContext</c> enthält Laufzeitinformationen über die Testausführung,
    ///   wie z.B. aktuelle Testeigenschaften, Testlaufdetails und Ausgabemöglichkeiten.
    ///   Er wird insbesondere genutzt, um Diagnosedaten oder zusätzliche Informationen
    ///   während der Ausführung eines Tests in den Test-Explorer auszugeben.
    /// </remarks>
    public TestContext? TestContext { get; set; }

    /// <summary>
    ///   Testet die Methode <c>Add</c> der Klasse <c>Calculator</c>, um sicherzustellen,
    ///   dass die Summe der beiden eingegebenen Werte korrekt berechnet wird.
    /// </summary>
    /// <remarks>
    ///   Dieser Test überprüft, ob durch die Methode <c>Add</c> das erwartete Ergebnis
    ///   zurückgegeben wird, wenn zwei Ganzzahlen als Eingaben bereitgestellt werden.
    ///   Der Test validiert die Berechnungslogik und stellt sicher, dass das Ergebnis
    ///   der Summe der Eingabewerte entspricht.
    /// </remarks>
    /// <exception cref="AssertFailedException">
    ///   Wird ausgelöst, wenn das berechnete Ergebnis nicht dem erwarteten Wert entspricht.
    /// </exception>
    /// <category>SampleModul</category>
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

      // Ausgabe im Test Explorer
      TestContext?.WriteLine($"Eingabe: {a}, {b} | Ergebnis: {result}");
    }
  }
}
```



