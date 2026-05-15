[_TOC_](_TOC_)

# Visual Studio Spickzettel (EN/DE)

Lehrperson arbeitet meist mit **English UI**, Studierende oft mit **Deutsch**. Diese Seite übersetzt die wichtigsten
Fenster, Menüs, Befehle, Debug- und Designer-Begriffe und erklärt kurz die Funktion. Tastenkürzel beziehen sich auf das
Standardprofil (Visual C#).

> Tipp: Sprachpakete verwaltet man im **Visual Studio Installer** unter *Language Packs* (Deutsch/English).

---

## 1) Wichtige Fenster / Views

| English (UI)                     | Deutsch (UI)                         | Shortcut                        | Kurzbeschreibung                                                                                              |
|----------------------------------|--------------------------------------|---------------------------------|---------------------------------------------------------------------------------------------------------------|
| **Solution Explorer**            | Projektmappen-Explorer               | `Ctrl` + `Alt` + `L`            | Zeigt Projekte, Dateien und deren Struktur an. Rechtsklick für *Add*, *Properties*, *Set as Startup Project*. |
| **Properties Window**            | Eigenschaftenfenster                 | `F4`                            | Eigenschaften des ausgewählten Elements (Form, Control, Datei).                                               |
| **Toolbox**                      | Toolbox                              | `Ctrl` + `Alt` + `X`            | Steuerelemente zum Ziehen in den Designer (WinForms/WPF).                                                     |
| **Error List**                   | Fehlerliste                          | Menü: Ansicht → Fehlerliste     | Compiler- und Analyser-Fehler/Warnungen. Doppelklick springt zur Stelle.                                      |
| **Output**                       | Ausgabefenster                       | `Ctrl` + `Alt` + `O`            | Build-, Debug- und Laufzeitmeldungen.                                                                         |
| **Solution/Project Properties**  | Eigenschaften (Projektmappe/Projekt) | Kontextmenü der Lösung/Projekte | Ziel-Framework, Startargumente, Build-Optionen, Ressourcen.                                                   |
| **Code Editor**                  | Code-Editor                          | `Ctrl` + `,` (Go to All)        | Schreiben, Navigieren, Refactorings.                                                                          |
| **Designer**                     | Entwurfsansicht                      | `Shift` + `F7`                  | Visuelle Oberfläche von Forms/Controls bearbeiten.                                                            |
| **Code View**                    | Codeansicht                          | `F7`                            | Code der Form/Klasse anzeigen.                                                                                |
| **NuGet Package Manager**        | NuGet-Pakete verwalten               | Projektrechtsklick              | Bibliotheken suchen, installieren, aktualisieren.                                                             |
| **Git Changes / Git Repository** | Git-Änderungen / Git-Repository      | Ansicht → Git-Änderungen        | Änderungen committen, Branches verwalten.                                                                     |

> Hinweis: Shortcuts können je nach VS-Version/Keymap variieren. Menüpfade funktionieren immer.

---

## 2) Menüs und typische Befehle

| Menu (EN)   | Menü (DE)   | Typische Befehle (EN → DE)                                                                    |
|-------------|-------------|-----------------------------------------------------------------------------------------------|
| **File**    | Datei       | New → Neu, Open → Öffnen, Save All → Alles speichern, Exit → Beenden                          |
| **Edit**    | Bearbeiten  | Undo/Redo → Rückgängig/Wiederholen, Find/Replace → Suchen/Ersetzen, Refactor → Umgestalten    |
| **View**    | Ansicht     | Solution Explorer → Projektmappen-Explorer, Error List → Fehlerliste, Output → Ausgabefenster |
| **Project** | Projekt     | Add Class → Klasse hinzufügen, Manage NuGet Packages → NuGet-Pakete verwalten                 |
| **Build**   | Erstellen   | Build Solution → Projektmappe erstellen, Rebuild, Clean                                       |
| **Debug**   | Debuggen    | Start/Continue → Starten/Fortsetzen, Attach to Process → An Prozess anhängen                  |
| **Test**    | Test        | Run/Debug Tests → Tests ausführen/debuggen                                                    |
| **Analyze** | Analysieren | Code Cleanup → Code bereinigen, Code Metrics → Code-Metriken                                  |
| **Tools**   | Extras      | Options → Optionen, Command Line → Eingabeaufforderung, NuGet Package Manager                 |
| **Window**  | Fenster     | Reset Window Layout → Fensterlayout zurücksetzen                                              |
| **Help**    | Hilfe       | View Help → Hilfe anzeigen, About → Info                                                      |

---

## 3) Build & Run

| Aktion (EN)                 | Aktion (DE)            | Shortcut               | Zweck                                    |
|-----------------------------|------------------------|------------------------|------------------------------------------|
| **Build Solution**          | Projektmappe erstellen | `Ctrl` + `Shift` + `B` | Kompiliert alle Projekte der Lösung.     |
| **Start Debugging**         | Debugging starten      | `F5`                   | Startet mit Debugger, Breakpoints aktiv. |
| **Start Without Debugging** | Starten ohne Debugging | `Ctrl` + `F5`          | Start ohne Debugger, schneller.          |
| **Stop Debugging**          | Debugging beenden      | `Shift` + `F5`         | Beendet laufendes Debugging.             |

---

## 4) Debugging: Fenster & Befehle

| English (UI)           | Deutsch (UI)          | Shortcut                        | Beschreibung                                    |
|------------------------|-----------------------|---------------------------------|-------------------------------------------------|
| **Breakpoint**         | Haltepunkt            | `F9`                            | An/aus an aktueller Zeile.                      |
| **Step Over**          | Schritt über          | `F10`                           | Nächste Zeile ausführen, Methoden überspringen. |
| **Step Into**          | Schritt hinein        | `F11`                           | In Methode hineinsteigen.                       |
| **Step Out**           | Schritt heraus        | `Shift` + `F11`                 | Aus Methode herausspringen.                     |
| **Watch**              | Überwachung           | Ansicht → Überwachung           | Ausdrücke beobachten.                           |
| **Locals**             | Lokal                 | Ansicht → Lokal                 | Lokale Variablen.                               |
| **Call Stack**         | Aufrufliste           | Ansicht → Aufrufliste           | Aktuelle Aufrufkette.                           |
| **Immediate Window**   | Direktfenster         | Debug → Fenster → Direktfenster | Ausdrücke zur Laufzeit auswerten.               |
| **Exception Settings** | Ausnahmeeinstellungen | Debug → Ausnahmeeinstellungen   | Verhalten bei Ausnahmen steuern.                |

---

## 5) Navigation, Bearbeitung & Refactorings

| English                            | Deutsch                            | Shortcut                                                | Nutzen                                                                        |
|------------------------------------|------------------------------------|---------------------------------------------------------|-------------------------------------------------------------------------------|
| **Quick Actions and Refactorings** | Schnelle Aktionen und Refactorings | `Ctrl` + `.`                                            | Fixes/Refactorings vorschlagen (z. B. using hinzufügen, Methode extrahieren). |
| **Rename**                         | Umbenennen                         | `F2` oder via `Ctrl` + `.`                              | Symbol projektweit konsistent umbenennen.                                     |
| **Extract Method**                 | Methode extrahieren                | `Ctrl` + `.`                                            | Markierten Code in eigene Methode auslagern.                                  |
| **Go to Definition**               | Gehe zu Definition                 | `F12`                                                   | Zur Definition springen.                                                      |
| **Peek Definition**                | Definition einsehen                | `Alt` + `F12`                                           | Definition inline anzeigen.                                                   |
| **Find All References**            | Alle Verweise suchen               | `Shift` + `F12`                                         | Verwendungsstellen auflisten.                                                 |
| **Go to (All)**                    | Gehe zu (Alles)                    | `Ctrl` + `,`                                            | Schnellsuche nach Typen, Dateien, Membern.                                    |
| **Format Document**                | Dokument formatieren               | `Ctrl` + `K`, dann `Ctrl` + `D`                         | Einheitliche Formatierung.                                                    |
| **Comment/Uncomment**              | Kommentar ein/aus                  | `Ctrl` + `K`, `Ctrl` + `C` / `Ctrl` + `K`, `Ctrl` + `U` | Kommentarblöcke setzen/entfernen.                                             |
| **Organize Usings**                | Using-Direktiven bereinigen        | `Ctrl` + `.`                                            | Unbenutzte entfernen, sortieren.                                              |

---

## 6) Projektverwaltung & NuGet

| English                         | Deutsch                 | Wo                          | Zweck                                                  |
|---------------------------------|-------------------------|-----------------------------|--------------------------------------------------------|
| **Manage NuGet Packages…**      | NuGet-Pakete verwalten… | Projektrechtsklick          | Pakete suchen, installieren, aktualisieren, entfernen. |
| **Restore**                     | Wiederherstellen        | Kontextmenü Lösung          | Pakete gemäss `PackageReference` neu beziehen.         |
| **Package Manager Console**     | Paket-Manager-Konsole   | Extras → NuGet              | PowerShell-Konsole für NuGet-Befehle.                  |
| **Project/Solution Properties** | Eigenschaften           | Rechtsklick → Eigenschaften | Ziel-Framework, Assembly-Infos, Build/Debug-Optionen.  |

**Begriffe:**  
Solution → **Projektmappe**, Project → **Projekt**, Class Library → **Klassenbibliothek**, Console App → *
*Konsolenanwendung**, Windows Forms App → **Windows Forms-App**, Designer file → **Designerdatei**, Resource file → *
*Ressourcendatei**, Output Path → **Ausgabepfad**.

---

## 7) WinForms: Wichtige Eigenschaften im Eigenschaftenfenster

| Property (EN)                    | Eigenschaft (DE)              | Gilt für             | Erklärung                                            |
|----------------------------------|-------------------------------|----------------------|------------------------------------------------------|
| **Name**                         | Name                          | Alle Controls        | Programmatischer Bezeichner.                         |
| **Text**                         | Text                          | Viele Controls/Form  | Sichtbarer Text (Button-Beschriftung, Fenstertitel). |
| **Enabled**                      | Aktiviert                     | Alle Controls        | Steuerung aktiv/deaktiviert.                         |
| **Visible**                      | Sichtbar                      | Alle Controls        | Sichtbarkeit umschalten.                             |
| **BackColor / ForeColor**        | Hintergrund-/Vordergrundfarbe | Viele Controls       | Farben anpassen.                                     |
| **Font**                         | Schriftart                    | Viele Controls       | Schriftart und -grösse.                              |
| **Dock**                         | Andocken                      | Viele Controls       | An Kanten andocken.                                  |
| **Anchor**                       | Anker                         | Viele Controls       | Abstand zu Kanten fixieren.                          |
| **Size / Location**              | Grösse / Position             | Viele Controls       | Pixelgrösse und -position.                           |
| **TabIndex / TabStop**           | TabIndex / TabStop            | Fokusreihenfolge     | Reihenfolge der Tab-Navigation.                      |
| **AutoSize**                     | AutoSize                      | Label, Button u. a.  | Grösse automatisch an Inhalt anpassen.               |
| **Checked**                      | Aktiviert (Checkbox/Radio)    | CheckBox/RadioButton | An/aus Zustand.                                      |
| **SelectedIndex / SelectedItem** | Ausgewählter Index/Eintrag    | ComboBox/ListBox     | Auswahl auslesen/setzen.                             |
| **DataSource**                   | Datenquelle                   | Listen/Grid          | Datenbindung für Listen/Tabellen.                    |
| **Image**                        | Bild                          | PictureBox/Button    | Bild festlegen.                                      |

---

## 8) WinForms: Häufige Steuerelemente

| Control (EN)            | Steuerlement (DE)       | Zweck                                     |
|-------------------------|-------------------------|-------------------------------------------|
| **Button**              | Schaltfläche            | Aktion auslösen bei Klick.                |
| **Label**               | Bezeichnungsfeld        | Textanzeige ohne Eingabe.                 |
| **TextBox**             | Textfeld                | Einzeilige Texteingabe.                   |
| **RichTextBox**         | RichTextfeld            | Mehrzeiliger, formatierter Text.          |
| **MaskedTextBox**       | Maskiertes Textfeld     | Eingabeformat erzwingen (z. B. Datum).    |
| **CheckBox**            | Kontrollkästchen        | Mehrfachauswahl ja/nein.                  |
| **RadioButton**         | Optionsfeld             | Exklusive Auswahl in Gruppe.              |
| **ComboBox**            | Kombinationsfeld        | Dropdown-Liste mit Auswahl.               |
| **ListBox**             | Listenfeld              | Liste von Einträgen.                      |
| **ListView**            | ListView                | Liste/Details mit Spalten.                |
| **DataGridView**        | DataGridView            | Tabellenartige Datenanzeige/-bearbeitung. |
| **PictureBox**          | PictureBox              | Bilder anzeigen.                          |
| **GroupBox**            | Gruppenfeld             | Controls logisch gruppieren.              |
| **Panel**               | Panel                   | Container für Layout.                     |
| **TabControl**          | Registersteuerelement   | Seiten per Tab wechseln.                  |
| **MenuStrip**           | Menüleiste              | Menüs für Form.                           |
| **ToolStrip**           | Symbolleiste            | Schaltflächen/Tools.                      |
| **StatusStrip**         | Statusleiste            | Statusanzeigen unten.                     |
| **Timer**               | Timer                   | Zeitgesteuerte Ereignisse.                |
| **OpenFileDialog**      | Datei öffnen-Dialog     | Datei auswählen lassen.                   |
| **SaveFileDialog**      | Speichern unter-Dialog  | Datei speichern lassen.                   |
| **FolderBrowserDialog** | Ordner auswählen-Dialog | Ordner wählen.                            |
| **ErrorProvider**       | Fehleranzeige           | Rotes Icon und Tooltip bei Validierung.   |

---

## 9) Mini-Lexikon (EN → DE)

- **Solution** → Projektmappe
- **Project** → Projekt
- **Folder** → Ordner
- **Reference** → Verweis
- **Build** → Erstellen
- **Rebuild** → Neu erstellen
- **Clean** → Bereinigen
- **Debug** → Debuggen
- **Release** → Release
- **Breakpoint** → Haltepunkt
- **Stack Trace / Call Stack** → Aufrufliste
- **Exception** → Ausnahme
- **Refactoring** → Umgestalten
- **Property** → Eigenschaft
- **Event** → Ereignis
- **Designer** → Entwurfsansicht
- **Code-behind** → Code-Behind-Datei

---

### Hinweise für den Unterricht

- Benennt Controls sinnvoll (**BtnSave**, **TxtName**), nicht **button1**.
- Nutzt *Properties Window* und *Events* (Blitzsymbol) für Ereignisse wie `Click`.
- Startprojekt setzen: Rechtsklick auf das gewünschte Projekt → **Als Startprojekt festlegen**.
- Wenn Fensterlayout „kaputt“ wirkt: **Fenster → Fensterlayout zurücksetzen**.

Viel Erfolg beim Bauen, Debuggen und nicht alles im Designer verklicken. 😉

