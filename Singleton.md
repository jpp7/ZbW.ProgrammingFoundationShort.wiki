# C# Pattern: Singleton (CH-Schreibweise) – Erklärung + Beispiele

> **Label:** Ausblick / Vertiefung  
> Design Patterns sind freiwilliger Ausblick. Wichtig ist zuerst, die Grundidee zu verstehen.


Ein **Singleton** stellt sicher, dass es von einer Klasse **genau eine Instanz** gibt und dass man diese Instanz zentral
verwenden kann.

> Achtung: In der Praxis ist Singleton oft „globaler Zustand“. Das kann sinnvoll sein, aber es macht Tests und
> Abhängigkeiten schnell unangenehm.

---

## 1) Wann wird Singleton verwendet?

Typische Motive:

- Prozess-weite **Konfiguration** (Settings)
- **Cache** (wenn du wirklich nur einen willst)
- **Logger** (wobei DI meistens besser ist)
- Zugriff auf eine Resource, die nur einmal existieren darf

---

## 2) Beispiel: Thread-sicheres Singleton mit `Lazy<T>`

```csharp
public sealed class AppConfig
{
    private static readonly Lazy<AppConfig> _instance =
        new(() => new AppConfig());

    public static AppConfig Instance => _instance.Value;

    public string EnvironmentName { get; set; } = "Prod";

    private AppConfig() { } // verhindert: new AppConfig() von aussen
}
```

**Verwendung:**

```csharp
var env = AppConfig.Instance.EnvironmentName;
AppConfig.Instance.EnvironmentName = "Test";
```

---

## 3) Vorteile

- garantiert eine Instanz
- zentraler Zugriff (kein „Durchreichen“)
- kann zentrale Ressourcen verwalten

## 4) Nachteile (die echten)

- **globaler Zustand** -> Tests werden schwierig (Reihenfolge/Seiteneffekte)
- **versteckte Abhängigkeiten** (Code sieht harmlos aus, zieht aber globalen Zustand)
- schwer kontrollierbare Lebensdauer/Initialisierung
- begünstigt „alles greift überall drauf zu“-Strukturen

---

## 5) Typische Alternative (empfohlen)

- **Dependency Injection (DI)**: Instanz als Singleton-Lebensdauer registrieren, aber nicht global-statisch zugreifbar
  machen.
    - Vorteil: Abhängigkeiten sind sichtbar und besser testbar.

---

## 6) Typische Fehler

- „Singleton für alles“ -> irgendwann besteht die App nur noch aus globalem Zustand.
- Singleton enthält zu viel Logik -> wird schnell zur God-Klasse.

---

## 7) Merksatz

**Singleton:** *Genau eine Instanz, zentral erreichbar (Achtung: globaler Zustand).*



