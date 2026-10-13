# MVC Beispiel mit Loader in C#

> **Label:** Ausblick / Vertiefung  
> Design Patterns sind freiwilliger Ausblick. Wichtig ist zuerst, die Grundidee zu verstehen.

## 🧠 Überblick

Dieses Beispiel zeigt ein einfaches MVC-Setup in C# mit:

- **Model**: Spieler (Daten + Logik)
- **View**: Konsolenausgabe (Darstellung)
- **Controller**: steuert den Ablauf
- **Loader**: liefert die Spieler (statt Hardcoding in Main)
- **Main**: verdrahtet alles und startet den Use Case

Ziel: saubere Trennung der Verantwortlichkeiten ohne unnötigen Overhead.

---

## 🧩 Architektur

| Bestandteil | Aufgabe                                  |
|-------------|------------------------------------------|
| Model       | Daten + Logik (Spieler, Punkte, Schaden) |
| View        | Darstellung (Konsole)                    |
| Controller  | steuert Ablauf                           |
| Loader      | lädt/erstellt Spieler                    |
| Main        | verbindet alles (Composition Root)       |

---

## 🧱 Model

```csharp
public class Spieler
{
    public string Name { get; }
    public int Punkte { get; private set; }

    public Spieler(string name)
    {
        Name = name;
        Punkte = 100;
    }

    public void ErleideSchaden(int schaden)
    {
        Punkte -= schaden;
        if (Punkte < 0)
        {
            Punkte = 0;
        }
    }

    public bool IstBesiegt => Punkte == 0;
}
```

### Erklärung

- Ein Spieler hat **Name** und **Punkte**
- Startwert ist **100 Punkte**
- Schaden reduziert Punkte
- Bei **0 Punkten ist der Spieler besiegt**

---

## 👁️ View

```csharp
public class SpielView
{
    public void ZeigeAngriff(string angreifer, string ziel)
    {
        Console.WriteLine($"{angreifer} greift {ziel} an!");
    }

    public void ZeigePunkte(string name, int punkte)
    {
        Console.WriteLine($"{name} hat jetzt {punkte} Punkte.");
    }

    public void ZeigeBesiegt(string name)
    {
        Console.WriteLine($"{name} wurde besiegt!");
    }
}
```

### Erklärung

- View enthält **nur Ausgabe**
- Keine Logik, keine Berechnung
- Einfach nur Anzeige

---

## 🎮 Controller

```csharp
public class SpielController
{
    private readonly SpielView _view;

    public SpielController(SpielView view)
    {
        _view = view;
    }

    public void Attackiere(Spieler angreifer, Spieler ziel)
    {
        _view.ZeigeAngriff(angreifer.Name, ziel.Name);

        ziel.ErleideSchaden(20);

        _view.ZeigePunkte(ziel.Name, ziel.Punkte);

        if (ziel.IstBesiegt)
        {
            _view.ZeigeBesiegt(ziel.Name);
        }
    }
}
```

### Erklärung

Der Controller:

1. erhält Eingaben (wer greift wen an)
2. ruft Logik im Model auf
3. sagt der View, was angezeigt werden soll

Er **erzeugt keine Spieler**, sondern arbeitet mit bestehenden Objekten.

---

## 📦 Loader (Datenquelle)

### Interface

```csharp
public interface ISpielerLoader
{
    (Spieler Spieler1, Spieler Spieler2) Load();
}
```

### Implementation

```csharp
public class SpielerLoader : ISpielerLoader
{
    public (Spieler Spieler1, Spieler Spieler2) Load()
    {
        // Hier könnten später DB, Datei oder API stehen
        return (
            new Spieler("Max"),
            new Spieler("Susi")
        );
    }
}
```

### Erklärung

Der Loader ist verantwortlich für:

- Erstellen oder Laden der Daten
- Trennung von Datenquelle und Logik

Heute: Hardcoded  
Morgen: Datei / Datenbank / API

---

## 🚀 Main (Composition Root)

```csharp
static void Main()
{
    ISpielerLoader loader = new SpielerLoader();
    var (spieler1, spieler2) = loader.Load();

    var view = new SpielView();
    var controller = new SpielController(view);

    controller.Attackiere(spieler1, spieler2);
}
```

### Erklärung

`Main` ist der **Startpunkt der Anwendung**:

1. lädt die Spieler über den Loader
2. erstellt View und Controller
3. startet den Ablauf

Hier wird alles **verdrahtet**, aber keine Logik implementiert.

---

## 🔄 Ablauf

1. Main lädt Spieler
2. Main erstellt View und Controller
3. Controller führt Angriff aus
4. Model wird verändert (Punkte sinken)
5. View zeigt Resultat an

---

## 🎯 Vorteile dieser Struktur

- klare Trennung von Verantwortlichkeiten
- austauschbare Datenquelle (Loader)
- Controller bleibt schlank
- besser testbar
- keine hardcodierten Daten im Controller

---

## 📌 Wichtige Regel

> Der Controller verwendet Daten – er erzeugt sie nicht.

---

## 🧾 Fazit

Dieses Beispiel zeigt ein kleines, aber sauberes MVC-Setup:

- verständlich für Unterricht
- erweiterbar für echte Projekte
- ohne unnötige Architektur-Übertreibung
