# Personenliste mit Array (Klasse statt `record`) – Schritt-für-Schritt

> **Label:** Üben / Vertiefung  
> **Voraussetzungen:** eigene Klassen (ab Block 06). Für Block 04 zuerst ein `string`-Array mit Methoden üben;
> diese Seite danach als Ausbau. Der Testteil (MSTest) ist freiwillig.  
> Diese Seite ist zum Nachbauen gedacht. Arbeite sie langsam durch und ändere danach kleine Details.

Diese Anleitung führt von Null zur eigenen, typisierten Personenliste auf Basis eines Arrays. Ziel: die Mechanik hinter
`List<T>` verstehen (Kapazität, Verschieben, Bounds), **ohne** gleich auf Komfort-APIs auszuweichen.

## 0) Ziel in einem Satz

> Baue eine Personenverwaltung mit eigener `PersonList`, die auf einem Array basiert und `Add`, `Remove`, `Find` und
`foreach` unterstützt.

**Lieferobjekte:** lauffähige App, kurze README, 5 grüne Tests.

---

## 1) Datenmodell definieren (Klasse)

Wir verwenden eine **Klasse** statt `record`. Konstruktor, nur-Getter-Properties, eine einfache `ToString`.

```csharp
using System;

public sealed class Person
{
    public Guid Id { get; }
    public string FirstName { get; }
    public string LastName { get; }
    public DateTime BirthDate { get; }

    public Person(Guid id, string firstName, string lastName, DateTime birthDate)
    {
        Id = id;
        FirstName = firstName ?? throw new ArgumentNullException(nameof(firstName));
        LastName = lastName ?? throw new ArgumentNullException(nameof(lastName));
        BirthDate = birthDate;
    }

    public override string ToString()
    {
        return FirstName + " " + LastName + " (" + Id + ")";
    }
}
```

Tipps:

- `Guid.NewGuid()` für neue Personen-Ids verwenden.
- Minimale Validierung reicht hier völlig.

---

## 2) API der Liste skizzieren (Signaturen zuerst)

Nur die Oberfläche festlegen. Implementierung in Schritt 4.

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

public sealed class PersonList : IEnumerable<Person>
{
    public int Count { get; }
    public int Capacity { get; }

    public Person this[int index] { get; set; }

    public void Add(Person person);
    public bool RemoveAt(int index);
    public bool RemoveById(Guid id);
    public bool TryGetById(Guid id, out Person person);
    public IEnumerable<Person> FindByLastNamePrefix(string prefix, StringComparison comparison = StringComparison.OrdinalIgnoreCase);
    public void Clear();

    public IEnumerator<Person> GetEnumerator();
    IEnumerator IEnumerable.GetEnumerator();
}
```

Klarheit vor Features. Erst wenn das läuft, kommt „nice to have“.

---

## 3) Drei Mikro-Tests schreiben (MSTest)

Die Tests bleiben bewusst klein und zielgenau.

```csharp
using System;
using Microsoft.VisualStudio.TestTools.UnitTesting;

[TestClass]
public class PersonListTests
{
    [TestMethod]
    public void Add_IncreasesCount()
    {
        var list = new PersonList();
        list.Add(new Person(Guid.NewGuid(), "Ada", "Lovelace", new DateTime(1815, 12, 10)));

        Assert.AreEqual(1, list.Count);
    }

    [TestMethod]
    public void RemoveAt_ShiftsItems()
    {
        var a = new Person(Guid.NewGuid(), "A", "A", DateTime.Today);
        var b = new Person(Guid.NewGuid(), "B", "B", DateTime.Today);
        var list = new PersonList();
        list.Add(a);
        list.Add(b);

        list.RemoveAt(0);

        Assert.AreEqual(1, list.Count);
        Assert.AreEqual(b, list[0]);
    }

    [TestMethod]
    public void Foreach_YieldsCountItems()
    {
        var list = new PersonList();
        for (int i = 0; i < 3; i++)
        {
            list.Add(new Person(Guid.NewGuid(), "N", i.ToString(), DateTime.Today));
        }

        var seen = 0;
        foreach (var _ in list)
        {
            seen++;
        }

        Assert.AreEqual(list.Count, seen);
    }
}
```

---

## 4) Liste implementieren (Array-Backing, Resize, Bounds)

Jetzt erst Code schreiben. Fokus: Kapazität verdoppeln, Elemente verschieben, Indizes prüfen.

```csharp
using System;
using System.Collections;
using System.Collections.Generic;

public sealed class PersonList : IEnumerable<Person>
{
    private Person[] _items;

    public PersonList(int initialCapacity = 4)
    {
        if (initialCapacity < 1)
        {
            initialCapacity = 4;
        }

        _items = new Person[initialCapacity];
        Count = 0;
    }

    public int Capacity
    {
        get
        {
            return _items.Length;
        }
    }

    public int Count { get; private set; }

    public Person this[int index]
    {
        get
        {
            CheckIndex(index);
            return _items[index];
        }
        set
        {
            CheckIndex(index);
            if (value == null)
            {
                throw new ArgumentNullException(nameof(value));
            }

            _items[index] = value;
        }
    }

    public void Add(Person person)
    {
        if (person == null)
        {
            throw new ArgumentNullException(nameof(person));
        }

        EnsureCapacity(Count + 1);
        _items[Count] = person;
        Count = Count + 1;
    }

    public void Clear()
    {
        Array.Clear(_items, 0, Count);
        Count = 0;
    }

    public IEnumerable<Person> FindByLastNamePrefix(string prefix, StringComparison comparison = StringComparison.OrdinalIgnoreCase)
    {
        if (prefix == null)
        {
            throw new ArgumentNullException(nameof(prefix));
        }

        for (int i = 0; i < Count; i++)
        {
            if (_items[i].LastName != null && _items[i].LastName.StartsWith(prefix, comparison))
            {
                yield return _items[i];
            }
        }
    }

    public IEnumerator<Person> GetEnumerator()
    {
        for (int i = 0; i < Count; i++)
        {
            yield return _items[i];
        }
    }

    public bool RemoveAt(int index)
    {
        if (index < 0 || index >= Count)
        {
            return false;
        }

        for (int i = index; i < Count - 1; i++)
        {
            _items[i] = _items[i + 1];
        }

        Count = Count - 1;
        _items[Count] = default!;
        return true;
    }

    public bool RemoveById(Guid id)
    {
        int idx = IndexOfById(id);
        if (idx >= 0)
        {
            return RemoveAt(idx);
        }

        return false;
    }

    public bool TryGetById(Guid id, out Person person)
    {
        int idx = IndexOfById(id);
        if (idx >= 0)
        {
            person = _items[idx];
            return true;
        }

        person = default!;
        return false;
    }

    IEnumerator IEnumerable.GetEnumerator()
    {
        return GetEnumerator();
    }

    private void CheckIndex(int index)
    {
        if ((uint)index >= (uint)Count)
        {
            throw new ArgumentOutOfRangeException(nameof(index), "Index " + index + " ausserhalb 0.." + (Count - 1));
        }
    }

    private void EnsureCapacity(int min)
    {
        if (Capacity >= min)
        {
            return;
        }

        int newCap = Capacity * 2;
        if (newCap < min)
        {
            newCap = min;
        }

        Array.Resize(ref _items, newCap);
    }

    private int IndexOfById(Guid id)
    {
        for (int i = 0; i < Count; i++)
        {
            if (_items[i].Id == id)
            {
                return i;
            }
        }

        return -1;
    }
}
```

Warum so „low-level“? Damit Kapazität, Kopieren und Off-by-one sichtbar werden. Danach darf gern `List<Person>`
verwendet werden.

---

## 5) Minimale Konsolen-UI (echte Benutzung)

Ein kleines Menü genügt zum Testen.

```csharp
using System;

public static class Program
{
    public static void Main()
    {
        var people = new PersonList();
        while (true)
        {
            Console.WriteLine("1) Add  2) List  3) Remove  0) Exit");
            string key = Console.ReadLine();
            switch (key)
            {
                case "1":
                {
                    Console.Write("Vorname: ");
                    string fn = Console.ReadLine() ?? "";
                    Console.Write("Nachname: ");
                    string ln = Console.ReadLine() ?? "";
                    var p = new Person(Guid.NewGuid(), fn, ln, DateTime.Today);
                    people.Add(p);
                    Console.WriteLine("OK: " + p);
                    break;
                }
                case "2":
                {
                    foreach (var person in people)
                    {
                        Console.WriteLine(person);
                    }
                    break;
                }
                case "3":
                {
                    Console.Write("Id: ");
                    Guid id;
                    string input = Console.ReadLine();
                    if (Guid.TryParse(input, out id))
                    {
                        if (people.RemoveById(id))
                        {
                            Console.WriteLine("Gelöscht.");
                        }
                        else
                        {
                            Console.WriteLine("Nicht gefunden.");
                        }
                    }
                    else
                    {
                        Console.WriteLine("Ungültige Id.");
                    }
                    break;
                }
                case "0":
                {
                    return;
                }
                default:
                {
                    Console.WriteLine("Ungültige Auswahl.");
                    break;
                }
            }
        }
    }
}
```

---

## 6) Qualität sichern

- Eingaben prüfen: leere Namen vermeiden.
- `TryGetById` nutzen statt blindem Index-Zugriff.
- Fehlertexte kurz und hilfreich.

---

## 7) Bonus (wenn Zeit übrig bleibt)

- **Sortieren**: z. B. nach `LastName` via Kopie in neues Array und `Array.Sort` mit Comparer.
- **Persistenz**: Save/Load als CSV oder JSON.
- **Suche**: `FindByLastNamePrefix` verwenden oder eine generische `Find`-Variante ergänzen.
- **Interfaces**: optional zusätzlich `IReadOnlyList<Person>` implementieren.

---

## 8) Abgabe-Checkliste

- [ ] README mit Ziel, Startanleitung, 3 Feature-Stichpunkte
- [ ] 5 Tests, alle grün
- [ ] Kein Crash bei schrägen Eingaben
- [ ] `foreach` funktioniert
- [ ] Mindestens ein Bonus umgesetzt
