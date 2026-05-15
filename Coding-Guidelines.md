# Coding Guidelines

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.


Diese Richtlinien gelten für alle Übungen und Projekte im Kurs.

---

## Zweck von Code-Konventionen

- Einheitliches Erscheinungsbild des Codes → Fokus auf Inhalt statt Layout.
- Schnellere Verständlichkeit durch vertraute Muster.
- Erleichtertes Kopieren, Ändern und Pflegen.
- Orientierung an **Best Practices** für C#.

---

## Namenskonventionen

- **Klassen / Interfaces / Enums / Properties:** PascalCase, Singular
- **Methoden:** PascalCase
- **Klassenvariablen (Felder):** `_camelCase` (mit Unterstrich-Präfix)
- **Variablen / Parameter:** camelCase
- **Code-Bezeichner:** Englisch; **Kommentare/Doku:** Deutsch
- Öffentliche Typen/Methoden: XML-Kommentare.

Beispiele:

```csharp
public class CodeConvention
{
    private int _classVariable = 0;

    public CodeConvention() { }

    public string MyPublicProperty { get; set; }
    private string MyPrivateProperty { get; set; }

    public void MyPublicMethod() { }
    private void MyPrivateMethod() { }
}
```

---

## Sortierreihenfolge innerhalb einer Klasse

1. Private Felder
2. Konstruktoren
3. Public Properties
4. Private Properties
5. Öffentliche Methoden
6. Private Methoden

---

## Form-Komponenten (WinForms) – Präfixe

Zur besseren Lesbarkeit werden für **UI-Komponenten** Präfixe verwendet.  
Diese Präfixe sind nicht von Microsoft vorgegeben, sondern kursintern definiert.

| Komponente    | Präfix | Beispiel        |
|---------------|--------|-----------------|
| Button        | Cmd    | `CmdStart`      |
| CheckBox      | Chk    | `ChkMale`       |
| ComboBox      | Cmb    | `CmbValues`     |
| GroupBox      | Grp    | `GrpSystem`     |
| Label         | Lbl    | `LblName`       |
| ListBox       | Lst    | `LstProducts`   |
| NumericUpDown | Num    | `NumValue`      |
| Panel         | Pnl    | `PnlSquare`     |
| RadioButton   | Rad    | `RadGreen`      |
| TrackBar      | Trk    | `TrkBrightness` |
| TextBox       | Txt    | `TxtFirstname`  |
| Timer         | Tmr    | `TmrLiveTime`   |

---

## Kommentare & Dokumentation

- **Alle `public` und `internal` Elemente sind mit XML-Kommentaren auf Deutsch zu dokumentieren.**
- Ziel: Verständlichkeit für Dritte (z. B. API-Doku, Intellisense).

Beispiel:

```csharp
/// <summary>
///   Repräsentiert eine Person im System.
/// </summary>
public class Person
{
    /// <summary>
    ///   Gibt den Vornamen zurück oder legt ihn fest.
    /// </summary>
    public string FirstName { get; set; }
}
```

---

## Sprache

- **C#-Code:** Englisch
- **Kommentare & Doku:** Deutsch

---

## Quellen

Weitere Informationen zu C#-Konventionen:  
[Microsoft Doku zu C# Coding Conventions](https://docs.microsoft.com/de-ch/dotnet/csharp/programming-guide/inside-a-program/coding-conventions)  


