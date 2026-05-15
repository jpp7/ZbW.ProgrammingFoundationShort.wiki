# C# Pattern: Factory (CH-Schreibweise) – Erklärung + Beispiele

> **Label:** Ausblick / Vertiefung  
> Design Patterns sind freiwilliger Ausblick. Wichtig ist zuerst, die Grundidee zu verstehen.


> **Ausblick:** Factory ist ein Design Pattern für später. Für den Short-Kurs reicht die Idee: Objekterzeugung kann in
> eine eigene Methode oder Klasse ausgelagert werden.

Eine **Factory** kapselt die **Erzeugung von Objekten**. Du schreibst also nicht ueberall `new`, sondern lässt passende
Objekte zentral erstellen.

Ziel:

- weniger `switch`/`if` im Kerncode
- entkoppelte, testbare Erzeugung
- komplexe Erstellung an einem Ort

---

## 1) Wann wird eine Factory verwendet?

Typische Motive:

- Objekterstellung ist komplex (viele Parameter, Validierung, Defaults)
- je nach Eingabe brauchst du **verschiedene Implementationen**
- du willst sauberen Code ohne „new-Explosion“
- du willst besser testen (Factory mockbar als Interface)

---

## 2) Beispiel: Simple Factory (Interface + Auswahl)

**Interface:**

```csharp
public interface INotificationSender
{
    void Send(string to, string message);
}
```

**Implementationen:**

```csharp
public sealed class EmailSender : INotificationSender
{
    public void Send(string to, string message)
        => Console.WriteLine($"Email an {to}: {message}");
}

public sealed class SmsSender : INotificationSender
{
    public void Send(string to, string message)
        => Console.WriteLine($"SMS an {to}: {message}");
}
```

**Factory:**

```csharp
public enum Channel
{
    Email,
    Sms
}

public static class NotificationFactory
{
    public static INotificationSender Create(Channel channel) =>
        channel switch
        {
            Channel.Email => new EmailSender(),
            Channel.Sms   => new SmsSender(),
            _ => throw new ArgumentOutOfRangeException(nameof(channel))
        };
}
```

**Verwendung:**

```csharp
var sender = NotificationFactory.Create(Channel.Email);
sender.Send("jp@example.com", "Hoi!");
```

---

## 3) Beispiel: Factory Method (Polymorphie statt switch)

```csharp
public abstract class Document
{
    public abstract void Print();
}

public sealed class PdfDocument : Document
{
    public override void Print() => Console.WriteLine("Print PDF");
}

public sealed class WordDocument : Document
{
    public override void Print() => Console.WriteLine("Print Word");
}

public abstract class DocumentCreator
{
    public abstract Document Create(); // Factory Method

    public void PrintDocument()
    {
        var doc = Create();
        doc.Print();
    }
}

public sealed class PdfCreator : DocumentCreator
{
    public override Document Create() => new PdfDocument();
}

public sealed class WordCreator : DocumentCreator
{
    public override Document Create() => new WordDocument();
}
```

---

## 4) Vorteile

- entkoppelt „Benutzung“ von „Erstellung“
- weniger verstreutes `new` und weniger `switch` im Kern
- besser testbar (Factory als Interface mockbar)
- einfacher erweiterbar (neue Typen mit weniger Änderungen)

## 5) Nachteile

- mehr Klassen/Code (Boilerplate)
- kann uebertrieben werden (Factory fuer triviale Objekte bringt wenig)

---

## 6) Typische Fehler

- Factory ohne echten Mehrwert: nur `new` verschoben, Problem nicht gelöst
- zu grosse Factory: macht wieder alles, nur an einem Ort (God-Factory)

---

## 7) Merksatz

**Factory:** *Objekte erzeugen lassen statt ueberall `new` zu schreiben.*



