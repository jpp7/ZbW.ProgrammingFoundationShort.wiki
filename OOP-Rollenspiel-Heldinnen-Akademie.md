# OOP-Rollenspiel: „Held*innen-Akademie“

> **Label:** Üben  
> Diese Seite ist zum Nachbauen gedacht. Arbeite sie langsam durch und ändere danach kleine Details.


> Ziel: OOP-Grundideen verstehen, **ohne eine einzige Codezeile**, nur mit Rollenspiel, Karten und einfachen
> Begriffen.  
> Dauer: ca. 2 Lektionen (2 × 45 Minuten)

---

## 0. Grundidee

Statt „`class Foo` & UML“ spielst du mit der Klasse eine kleine Welt:

> „Wir bauen zusammen eine Welt mit Figuren, Eigenschaften und Fähigkeiten.  
> Genau das macht OOP auch – einfach sonst in C# und ohne Lego.“

**Material:**

- Moderationskarten oder A4-Papier
- Stifte
- Post-its in 2 Farben
- Optional: Lego-Figuren / -Steine

---

## 1. Klassen vs. Objekte: Bauplan vs. konkrete Figur

**Lernziel:** Unterschied zwischen *Klasse* und *Objekt* sitzt.

**Zeit:** 10–15 Minuten

### Ablauf

1. Du zeichnest vorne einen Bauplan:

   Titel: **SPIELFIGUR**  
   Eigenschaften (Properties):
    - Name
    - Leben
    - Energie
    - Level

   Fähigkeiten (Methoden):
    - Angreifen
    - Heilen
    - Laufen

   Kommentar dazu:

   > „Das ist der **Bauplan**. In OOP nennt man das eine *Klasse*.  
   > Noch keine echte Figur, nur das Rezept.“

2. Die Lernenden erhalten leere „Charakterbögen“ (Kopie des Plans) und füllen sie aus:

    - Name: z.B. „Orkkrieger“, „Heilerin“, „Hacker“, „Magier“ …
    - Leben / Energie / Level mit Zahlen
    - Eine eigene Spezialfähigkeit erfinden

3. Begriffsklärung im Plenum:

    - Der Plan vorne: **Klasse**
    - Jeder ausgefüllte Bogen: **Objekt** (Instanz)
    - Gleiche Struktur, andere Werte

### Merksatz (an die Tafel)

> **Klasse** = Bauplan  
> **Objekt** = Ding, das nach dem Bauplan gebaut wurde

---

## 2. Eigenschaften & Methoden: Daten vs. Verhalten

**Lernziel:** Unterschied zwischen *Eigenschaften* (Daten) und *Methoden* (Aktionen) verstehen.

**Zeit:** 10–15 Minuten

### Ablauf

1. Die Lernenden markieren auf ihrem Bogen:

    - Eigenschaften: alles, was man **messen oder beschreiben** kann  
      (Name, Leben, Energie, Klasse, Level usw.)
    - Methoden: alles, was die Figur **tun** kann  
      (Angreifen, Heilen, Laufen, Spezialfähigkeit …)

2. Kurze Einstufungsrunde:

    - „Ist **Geschwindigkeit** eine Eigenschaft oder eine Methode?“ → Eigenschaft
    - „Ist **Springen** eine Eigenschaft oder eine Methode?“ → Methode

3. Mini-Rollenspiel:

   Du rufst einzelne Figuren auf:

    - „Figur X, führe `Angreifen` aus.“  
      → Person macht eine kleine Geste oder sagt: „Ich greife an!“
    - „Figur Y, führe `Heilen` aus.“
    - Optional: Spezialmethoden vorführen lassen.

### Verbale Brücke zu C#

> „In C# heissen Eigenschaften *Properties* und die Aktionen *Methoden*.  
> Technisch sind Methoden Funktionen, die zu einer Klasse gehören – Details schauen wir uns später im Code an.“

---

## 3. Kapselung: Was ist privat, was darf nach aussen?

**Lernziel:** Kapselung als Schutz des Innenlebens verstehen, ohne `get`/`set`-Details.

**Zeit:** ca. 15 Minuten

### Vorbereitung

Du baust eine „Geheimbox“:

- Kleine Schachtel oder undurchsichtige Tüte
- Innen: ein Blatt mit z.B.:
    - „Lebenspunkte: 75“
    - „Energie: 30“

### Ablauf

1. Du erklärst:

   > „Hier drin liegen die **inneren Daten** einer Figur.  
   > Ihr dürft nicht direkt reinschauen und nichts direkt ändern.“

2. Aussen klebst du Zettel mit „erlaubten Knöpfen“:

    - `ZeigeLebenspunkte()`
    - `NehmeSchaden(int punkte)`
    - `Heile(int punkte)`

3. Spiel:

    - Lernende dürfen nur über diese „Methoden“ interagieren:
        - „Ich rufe `NehmeSchaden(10)` auf.“  
          → Du passt im Inneren die Lebenspunkte an.
        - „Ich rufe `Heile(5)` auf.“  
          → Du änderst wieder intern.
    - Bei `ZeigeLebenspunkte()` gibst du den aktuellen Wert bekannt.

### Erklärblock

- Innen in der Box: **private Daten**
- Zettel aussen: **öffentliche Schnittstelle**

> „Niemand darf direkt im Inneren an den Werten drehen.  
> Von aussen sieht man nur die Methoden. Wie es innen gespeichert ist, ist versteckt.“

### Merksatz

> **Kapselung** = Innenleben verstecken, nach aussen nur sinnvolle Knöpfe anbieten.

---

## 4. Vererbung: Gemeinsamkeiten wiederverwenden

**Lernziel:** *Basisklasse* vs. *abgeleitete Klassen* verstehen.

**Zeit:** ca. 15 Minuten

### Setting: „Familie Fahrzeuge“

1. Gemeinsamer Bauplan an der Tafel:

   **FAHRZEUG**  
   Eigenschaften:
    - Geschwindigkeit
    - Gewicht
    - Farbe

   Methoden:
    - `Bewegen()`
    - `Stoppen()`

2. Gruppenarbeit (je 3–4 Personen):

    - Gruppe 1: **Auto**
    - Gruppe 2: **Velo**
    - Gruppe 3: **Zug**
    - Gruppe 4: **Flugzeug**

   Jede Gruppe erhält ein Blatt:

   **AUTO**  
   Erbt von: **FAHRZEUG**

   Zusätzliche Eigenschaften:
    - AnzahlTüren

   Zusätzliche Methoden:
    - `KofferraumÖffnen()`

   Analog für Velo, Zug, Flugzeug:  
   Sie übernehmen alles von **FAHRZEUG** und ergänzen Spezielles.

3. Kurzpräsentation der Gruppen:

    - „Was habt ihr von *Fahrzeug* übernommen?“
    - „Was ist bei euch zusätzlich dazugekommen?“

### Erklärblock

> „Wir bauen zuerst einen allgemeinen Bauplan (**Fahrzeug**).  
> Spezielle Varianten (**Auto**, **Zug**) *erben* alles und erweitern ihn.“

Optional mit deinen Spielcharakteren:

- Basisklasse: **SPIELFIGUR**
- Abgeleitete Klassen: **Krieger**, **Magier**, **Heiler**
- Alle erben: Leben, Level, `Bewegen()`
- Jede Klasse hat ihre eigenen Spezialmethoden (`Schwertangriff()`, `ZauberWirken()`, …)

---

## 5. Polymorphie: Ein Befehl, viele Reaktionen

**Lernziel:** „Polymorphie“ als sinnvolles Verhalten erleben, nicht als Fremdwort.

**Zeit:** 10–15 Minuten

### Variante A: Fahrzeuge

1. Alle Gruppen behalten ihre Fahrzeug-Typen.
2. Gemeinsame Methode: `Bewegen()`

   Du rufst auf:

   > „Alle **Fahrzeuge**: führt `Bewegen()` aus.“

   Reaktionen:

    - Auto: „Ich fahre auf der Strasse.“
    - Zug: „Ich fahre auf Schienen.“
    - Flugzeug: „Ich fliege in der Luft.“
    - Velo: „Ich fahre mit Muskelkraft.“

### Variante B: Spielfiguren

1. Alle nehmen ihre Spielfiguren von ganz am Anfang.
2. Gemeinsame Methode: `Angreifen()`

   Du rufst:

   > „Alle **Figuren**: führt `Angreifen()` aus.“

   Beispiele:

    - Krieger: Schwertbewegung
    - Magier: Zaubergeste / „Ich wirke einen Feuerball!“
    - Bogenschütze: Pfeil-Geste
    - Heiler: „Ich greife mit Lichtmagie an.“

### Pointe

> Alle reagieren auf **denselben Befehl** (`Bewegen()` oder `Angreifen()`),  
> aber jede Klasse setzt ihn **anders** um.

### Merksatz

> **Polymorphie** = ein gemeinsamer Befehl, viele konkrete Ausführungen.

---

## 6. Abschluss & Brücke zu C#

**Zeit:** 5–10 Minuten

### Gemeinsame Zusammenfassung

Begriffe sammeln und an die Tafel schreiben:

- **Klasse** = Bauplan
- **Objekt** = konkrete Instanz des Bauplans
- **Eigenschaften (Properties)** = Daten einer Klasse / Figur
- **Methoden** = Aktionen / Fähigkeiten
- **Kapselung** = Innenleben verstecken, nur definierte Zugriffe erlauben
- **Vererbung** = allgemeinen Bauplan wiederverwenden und spezialisieren
- **Polymorphie** = gleicher Methodenname, unterschiedliche Umsetzung

### Ein Bild an der Tafel

Ein einfaches Diagramm:

- Rechteck „**Spielfigur**“
    - Bereich „Eigenschaften“
    - Bereich „Methoden“
- Pfeile zu:
    - „Krieger“
    - „Magier“
    - „Heiler“

> „Heute haben wir nur gespielt.  
> Im nächsten Schritt ersetzen wir Karten und Gesten durch C#-Code –  
> die Denkmuster bleiben genau gleich.“

---



