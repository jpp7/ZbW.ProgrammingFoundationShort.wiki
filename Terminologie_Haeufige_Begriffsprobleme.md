# C# Terminologie – Häufige Begriffsprobleme

> **Label:** Nachschlagen  
> Kompakte Übersicht zum schnellen Wiederfinden von Syntax, Begriffen und Beispielen.


**Warum wir im Unterricht sauber unterscheiden müssen**

> Ziel dieses Dokuments ist es, **Begriffsverwirrung zu vermeiden**,  
> **einheitliche Sprache** im Kurs zu etablieren.

---

## Ausgangslage

In den Folien, im Unterricht und in älteren Unterlagen werden teilweise **unterschiedliche oder umgangssprachliche
Begriffe** verwendet, die **in C# technisch nicht korrekt** oder **mehrdeutig** sind.

Das führt zu:

- Unsicherheit bei Studierenden
- falschen Antworten

---

## Zentrale Problembereiche

### ❌ Begriff: *Klassenvariable*

**Wird verwendet für:**

- Felder in einer Klasse
- statische Variablen

**Problem:**

- Kein offizieller C#-Begriff
- Suggeriert automatisch `static`
- Mehrdeutig

**✅ Korrekte Begriffe:**

- `Field` (Instanzfeld)
- `Static Field` (statisches Feld)

---

### ❌ Begriff: *Globale Variable*

**Beispiel aus Folien:**

```csharp
private int counter;
```

**Problem:**

- In C# gibt es **keine globalen Variablen**
- Das ist ein **Field einer Klasse**, kein globaler Speicher

**✅ Korrekte Begriffe:**

- `Field`
- `Instance Field`

---

### ❌ Begriff: *Eigenschaftsmethode*

**Wird gemeint:**

- Property mit `get` / `set`

**Problem:**

- Properties sind **keine Methoden**
- `get` und `set` sind **Accessor**
- Technisch falsche Bezeichnung

**✅ Korrekte Begriffe:**

- `Property`
- `Accessor (get / set)`

---

### ❌ Begriff: *Datenfeld*

**Wird verwendet für:**

- Arrays (`int[] data`)
- Klassenfelder (`private int value`)

**Problem:**

- Ein Wort für **zwei völlig unterschiedliche Konzepte**

**✅ Korrekte Begriffe:**

- `Array`
- `Field`

---

### ⚠️ Unscharfe Sammelbegriffe

| Begriff            | Problem                |
|--------------------|------------------------|
| Member             | Zu unspezifisch        |
| Element            | Kann alles bedeuten    |
| Objektvariable     | Meist Referenzvariable |
| Komplexer Datentyp | Unpräzise              |

**Empfehlung:**  
Nur verwenden, wenn bewusst **allgemein** gesprochen wird.

---

## Verbindliche Terminologie

| Konzept             | Verwendeter Begriff |
|---------------------|---------------------|
| Variable in Methode | Local Variable      |
| Variable in Klasse  | Field               |
| Statisches Feld     | Static Field        |
| Zugriff auf Daten   | Property            |
| Verhalten / Logik   | Method              |
| Metadaten (`[]`)    | Attribute           |

---

## Merksätze für den Unterricht

- Es gibt **keine globalen Variablen in C#**
- Nicht jedes Feld ist `static`
- Properties sind **keine Methoden**
- Attribute sind **keine Daten**
- Methoden speichern **keinen Zustand**

---



