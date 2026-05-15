# Schlüsselwörter in C# (Cheatsheet)

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.


> **Für den Short-Kurs wichtig:** `class`, `public`, `private`, `static`, `const`, `readonly`, `new`, `this`, `base`,
`virtual`, `override`, `abstract`, `interface`.  
> Andere Schlüsselwörter sind zum Nachschlagen gedacht und müssen nicht alle aktiv beherrscht werden.

Eine kuratierte Übersicht der wichtigsten C#-Schlüsselwörter (inkl. einiger kontextueller Schlüsselwörter) mit kurzer
Beschreibung und Mini-Beispiel – sortiert nach praktischer Wichtigkeit für den Alltag. Beispiele sind möglichst knapp
gehalten.

> Hinweis: C# kennt „echte“ Schlüsselwörter (reserviert) und „kontextuelle“ Schlüsselwörter (nur in bestimmten Kontexten
> reserviert, z. B. `var`, `where`, `record`, `with`). Beide sind hier aufgenommen, wenn sie in der Praxis wichtig sind.

| Schlüsselwort                                          | Zweck/Beschreibung                                                                                  | Mini-Beispiel                                                                |
|--------------------------------------------------------|-----------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| if / else                                              | Bedingte Verzweigung.                                                                               | `if (x > 0) { Do(); } else { Dont(); }`                                      |
| switch / case / default                                | Mehrfachverzweigung; seit C# 8 auch als Ausdruck; `when` für Guards.                                | `switch (day) { case DayOfWeek.Monday: Do(); break; default: Rest(); }`      |
| for                                                    | Zählschleife.                                                                                       | `for (int i = 0; i < n; i++) Console.WriteLine(i);`                          |
| foreach                                                | Iteration via patternbasierter Enumeration (klassisch oft über `IEnumerable`).                      | `foreach (var item in list) Process(item);`                                  |
| while / do                                             | Bedingte Schleifen (Ein-/Nachtest).                                                                 | `while (ready) Tick();` / `do { Tick(); } while (ready);`                    |
| break                                                  | Schleife/Switch verlassen.                                                                          | `while (true) { break; }`                                                    |
| continue                                               | Nächste Schleifeniteration.                                                                         | `for (...) { if (skip) continue; Work(); }`                                  |
| return                                                 | Methode verlassen und optional Wert zurückgeben.                                                    | `int Sum(int a, int b) { return a + b; }`                                    |
| try / catch / finally                                  | Ausnahmebehandlung; Cleanup in `finally`.                                                           | `try { Do(); } catch (Exception ex) { Log(ex); } finally { Close(); }`       |
| throw                                                  | Eine Ausnahme auslösen/weiterwerfen.                                                                | `if (arg is null) throw new ArgumentNullException(nameof(arg));`             |
| using (Anweisung)                                      | Ressource deterministisch freigeben (`IDisposable`).                                                | `using var fs = File.OpenRead(p);`                                           |
| using (Direktive) / `global using` / `using static`    | Namespace importieren, global machen oder statische Member direkt einbinden.                        | `using System.Text;` · `global using MyLib;` · `using static System.Math;`   |
| var (kontextuell)                                      | Typinferenz bei Lokalen.                                                                            | `var total = prices.Sum(); // Typ aus rechter Seite`                         |
| dynamic                                                | Spätes Binden (Runtime-Dispatch).                                                                   | `dynamic d = Get(); d.Run();`                                                |
| bool / int / string / double / decimal / char / object | Häufige eingebaute Typalias.                                                                        | `string name = "Anna"; int n = 42; decimal price = 9.99m;`                   |
| true / false                                           | Boolesche Literale.                                                                                 | `bool ok = true; if (!ok) return;`                                           |
| null                                                   | Null-Literal (kein Objektwert).                                                                     | `string? s = null;`                                                          |
| class                                                  | Referenztyp deklarieren.                                                                            | `public class Customer { }`                                                  |
| struct                                                 | Werttyp deklarieren.                                                                                | `public struct Point { public int X, Y; }`                                   |
| interface                                              | Vertrag ohne Implementierung.                                                                       | `public interface IRepository { void Add(Item i); }`                         |
| enum                                                   | Aufzählungstyp.                                                                                     | `enum Color { Red, Green, Blue }`                                            |
| record / record struct (kontextuell)                   | Datenträger mit Value-Semantik, `with`-Kopie.                                                       | `public record Person(string Name, int Age); var p2 = p1 with { Age = 30 };` |
| namespace                                              | Namensraum definieren; auch dateibezogen (file-scoped, C# 10).                                      | `namespace MyApp.Core { class A {} }` · `namespace MyApp.Core;`              |
| public / private / protected / internal                | Zugriffsmodifizierer.                                                                               | `public class A { private int x; }`                                          |
| protected internal / private protected                 | Kombinierte Sichtbarkeiten.                                                                         | `private protected int x;`                                                   |
| static                                                 | Statisches Member/Typ.                                                                              | `public static class MathEx { public static int Two => 2; }`                 |
| readonly                                               | Nur im Konstruktor/Init setzbar (Felder); bei `struct`: unveränderliche Instanz und weniger Kopien. | `readonly int _id;` · `public readonly struct Angle { ... }`                 |
| const                                                  | Compiler-Konstante (zur Compile-Zeit bekannt).                                                      | `public const double PI = 3.14159;`                                          |
| new                                                    | Instanzierung oder Verbergen (new-Modifier); Zieltypinferenz `new()`.                               | `var list = new List<int>(); var s = new();`                                 |
| this                                                   | Aktuelle Instanz referenzieren; auch Indexer/Erweiterungsmethoden.                                  | `this.Value = 1;`                                                            |
| base                                                   | Basisklassenmember ansprechen.                                                                      | `base.ToString()`                                                            |
| void                                                   | Rückgabetyp „kein Wert“.                                                                            | `void Log(string m) { ... }`                                                 |
| out / ref / in                                         | Parameterübergabe per Referenz (`out`=Ausgabe, `ref`=beides, `in`=readonly).                        | `bool TryParse(string s, out int n)`                                         |
| params                                                 | Variable Argumentliste (letzter Parameter).                                                         | `int Sum(params int[] xs) => xs.Sum();`                                      |
| is / as                                                | Typprüfung bzw. sichere Konversion (null bei Fehlschlag).                                           | `if (obj is string s) Use(s); var b = obj as Button;`                        |
| switch-Ausdruck (mit `switch`)                         | Ausdrucksform von `switch`.                                                                         | `var sign = x switch { > 0 => "+", < 0 => "-", _ => "0" };`                  |
| when (kontextuell)                                     | Guard in `switch`/Pattern.                                                                          | `case var n when n > 10: ...`                                                |
| pattern-keywords: `and`, `or`, `not`, `_`              | Musterkombinationen/Discard.                                                                        | `if (obj is int and > 0) { ... }`                                            |
| Null-Prüfungen: `?`, `??`, `??=` (Operatoren)          | Null-sichere Navigation/Zuweisung.                                                                  | `name ??= "Unbekannt"; var len = s?.Length ?? 0;`                            |
| Null-Forgiving: `!` (Operator)                         | Compiler mitteilen, dass ein Ausdruck nicht null ist.                                               | `string s = maybeNull!;`                                                     |
| nameof (kontextuell)                                   | Name als String zur Compile-Zeit.                                                                   | `throw new ArgumentNullException(nameof(path));`                             |
| typeof / sizeof                                        | Typ-/Grösseninfo zur Compile-Zeit.                                                                  | `var t = typeof(string);`                                                    |
| default                                                | Standardwert eines Typs (auch als Ausdruck).                                                        | `T v = default; var zero = default(int);`                                    |
| checked / unchecked                                    | Überlaufprüfung für ganzzahlige Arithmetik (als Block oder Ausdruck).                               | `int y = checked(x + 1);`                                                    |
| lock                                                   | Thread-sichere Exklusivsperre.                                                                      | `lock (_sync) { Do(); }`                                                     |
| async / await                                          | Asynchrone Programmierung (`Task`).                                                                 | `async Task Go() { await Task.Delay(100); }`                                 |
| await using / IAsyncDisposable                         | Asynchron freigebbare Ressourcen.                                                                   | `await using var c = await OpenAsync();`                                     |
| await foreach / IAsyncEnumerable<T>                    | Asynchrone Iteration über Datenströme.                                                              | `await foreach (var row in stream) Process(row);`                            |
| yield return / yield break                             | Iteratoren (`IEnumerable` erzeugen).                                                                | `IEnumerable<int> Gen() { yield return 1; }`                                 |
| delegate                                               | Delegattyp definieren.                                                                              | `public delegate int Op(int a, int b);`                                      |
| event                                                  | Ereignisse deklarieren.                                                                             | `public event EventHandler? Click;`                                          |
| get / set / init                                       | Accessor von Properties; `init` nur bei Objektinitialisierung setzbar.                              | `public string Name { get; init; }`                                          |
| value                                                  | Platzhalter im Setter/Accessor.                                                                     | `set { _name = value; }`                                                     |
| operator / implicit / explicit                         | Benutzerdef. Operatoren/Konversionen.                                                               | `public static implicit operator string(User u) => u.Name;`                  |
| abstract / virtual / override / sealed                 | Vererbungssteuerung.                                                                                | `public abstract class A { public abstract void M(); }`                      |
| partial                                                | Typ/Methoden auf mehrere Dateien aufteilen.                                                         | `public partial class A { }`                                                 |
| extern                                                 | Externe Implementierung (z. B. P/Invoke).                                                           | `extern void Native();`                                                      |
| unsafe / fixed / stackalloc                            | Unsicherer Kontext/Pointer/Stack-Allokation.                                                        | `unsafe { int* p = stackalloc int[10]; }`                                    |
| ref / readonly struct (kontextuell)                    | Spezielle Struct-Semantik (`ref`-Semantik bzw. unveränderlich).                                     | `public readonly struct Angle { ... }`                                       |
| file (kontextuell, C# 11)                              | Dateibezogene Sichtbarkeit (nur in Datei sichtbar).                                                 | `file class Helpers { }`                                                     |
| required (kontextuell, C# 11)                          | Pflicht-Initialisierung von Properties.                                                             | `public required string Name { get; init; }`                                 |
| where (kontextuell)                                    | Generische Typbeschränkungen.                                                                       | `class Repo<T> where T : IEntity, new() { }`                                 |
| new() (Constraint)                                     | Parameterloser Konstruktor als Constraint.                                                          | `where T : new()`                                                            |
| global (kontextuell)                                   | Gilt global (z. B. `global using`).                                                                 | `global using System;`                                                       |
| alias (per using)                                      | Namespace-/Typalias via `using`.                                                                    | `using IO = System.IO;`                                                      |
| goto                                                   | Sprung zu Label/Case.                                                                               | `goto Retry;`                                                                |
| nint / nuint                                           | Native-breite Ganzzahlen (plattformabhängige Bitbreite).                                            | `nint p = (nint)ptr;`                                                        |
| base(...) (Konstruktoraufruf)                          | Basiskonstruktor aufrufen.                                                                          | `public D() : base(42) { }`                                                  |
| this(...) (Konstruktorverkettung)                      | Anderen Konstruktor der gleichen Klasse aufrufen.                                                   | `public C() : this(0) { }`                                                   |

## Hinweise zur Wichtigkeit/Einordnung

- Oben stehen die Keywords, die du in fast jedem Projekt brauchst (Kontrollfluss, Fehlerbehandlung, Typ-/OOP-Grundlagen,
  `using`, `var`, Null-Handhabung, async/await).
- Darauf folgen OOP-Feinheiten, Generics/Constraints, Operator-Überladungen, Ereignisse, Iteratoren, Threading-Hilfen.
- Zum Schluss eher fortgeschrittene oder seltene Sprachfeatures (`unsafe`, P/Invoke, `volatile`-nahe Themen, spezielle
  Struct-Formen, `file`, `required`, `nint`/`nuint`).

## Mini-Cheats

- Muster (Pattern Matching): kombiniere `is`, `switch`, `when`, `and`/`or`/`not` für präzise Ausdrücke.
- Null-Sicherheit: `?`, `??`, `??=` und Nullable-Referenztypen (`string?`) konsequent nutzen; in seltenen Fällen `!`.
- Ressourcen: Bevorzuge `using var` bzw. `await using` für kurzlebige (a)synchron freigebbare Objekte.
- Async: Vermeide `async void`; benutze `async Task`/`async Task<T>`.
- Namespaces: Für kurze Dateien bietet sich der file-scoped Namespace an (`namespace MyApp;`).



