# Testing in C#

> **Label:** Kern / Nachschlagen  
> **Ziel:** Du kannst einfache Unit Tests schreiben, verstehst was sie prüfen und kannst sie in Visual Studio ausführen.

Tests helfen dir, sicherzustellen, dass dein Code das tut, was er soll – auch nach Änderungen. Ein Test ist ein kleines Programm, das deinen Code aufruft und das Ergebnis mit einem erwarteten Wert vergleicht.

---

## 1. Was ist ein Unit Test?

Ein Unit Test prüft **eine einzelne Methode oder Funktion** isoliert. Er beantwortet die Frage: Liefert diese Methode für eine bestimmte Eingabe das richtige Ergebnis?

```csharp
// Zu testende Methode
public static class Calculator
{
    public static int Add(int a, int b) => a + b;
}

// Test dazu
[TestMethod]
public void Add_TwoPositiveNumbers_ReturnsCorrectSum()
{
    int result = Calculator.Add(3, 4);
    Assert.AreEqual(7, result); // erwartet 7
}
```

---

## 2. Testprojekt in Visual Studio anlegen

1. Rechtsklick auf die Solution → **Add → New Project**
2. Projekttyp: **MSTest Test Project** wählen
3. Namen vergeben, z. B. `MyApp.Tests`
4. Im Testprojekt: Referenz auf dein Hauptprojekt hinzufügen (Rechtsklick → Add Project Reference)

---

## 3. Struktur eines Tests: Arrange – Act – Assert

Das AAA-Muster ist der Standard für Unit Tests:

```csharp
[TestMethod]
public void Divide_ValidNumbers_ReturnsCorrectResult()
{
    // Arrange – Vorbereitung: Was brauchst du für den Test?
    double a = 10;
    double b = 2;

    // Act – Aktion: Was rufst du auf?
    double result = Calculator.Divide(a, b);

    // Assert – Prüfung: Ist das Ergebnis korrekt?
    Assert.AreEqual(5.0, result);
}
```

| Phase | Bedeutung |
|---|---|
| **Arrange** | Eingaben und Zustand vorbereiten |
| **Act** | Methode aufrufen |
| **Assert** | Ergebnis prüfen |

---

## 4. Häufige Assert-Methoden

```csharp
Assert.AreEqual(expected, actual);          // Werte gleich?
Assert.AreNotEqual(expected, actual);       // Werte ungleich?
Assert.IsTrue(condition);                   // Bedingung wahr?
Assert.IsFalse(condition);                  // Bedingung falsch?
Assert.IsNull(obj);                         // Ist null?
Assert.IsNotNull(obj);                      // Ist nicht null?
Assert.ThrowsException<ArgumentException>( // Wirft Exception?
    () => Calculator.Divide(10, 0));
```

---

## 5. Tests ausführen

- **Test Explorer** öffnen: Menü **Test → Test Explorer**
- Alle Tests starten: `Ctrl` + `R`, dann `A`
- Einzelnen Test starten: Rechtsklick auf den Test → **Run**

Grüner Haken = Test bestanden. Rotes Kreuz = Test fehlgeschlagen.

---

## 6. Wann schreibt man Tests?

| Situation | Empfehlung |
|---|---|
| Methode mit Berechnung | Immer testen |
| Methode mit Randfällen (0, null, leer) | Randfälle explizit testen |
| Methode, die nur ausgibt | Schwieriger – oft nicht direkt testbar |
| Nach einem Bugfix | Test schreiben, der den Bug reproduziert |

---

## 7. Beispiel: Methode mit Randfällen testen

```csharp
public static class StringHelper
{
    public static bool IsNullOrEmpty(string? text)
    {
        return string.IsNullOrEmpty(text);
    }
}

[TestMethod]
public void IsNullOrEmpty_NullInput_ReturnsTrue()
{
    Assert.IsTrue(StringHelper.IsNullOrEmpty(null));
}

[TestMethod]
public void IsNullOrEmpty_EmptyString_ReturnsTrue()
{
    Assert.IsTrue(StringHelper.IsNullOrEmpty(""));
}

[TestMethod]
public void IsNullOrEmpty_NonEmptyString_ReturnsFalse()
{
    Assert.IsFalse(StringHelper.IsNullOrEmpty("Hallo"));
}
```

Für jeden Randfalltyp ein eigener Test – so siehst du sofort, welcher Fall fehlschlägt.

---

## Merksatz

> Ein Test besteht aus drei Teilen: Vorbereiten, Aufrufen, Prüfen. Schreibe für jeden Randfallfall einen eigenen Test.
