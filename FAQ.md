# FAQ – Häufige Fragen

> **Label:** Nachschlagen  
> **Ziel:** Du findest schnelle Antworten auf häufige Fragen ohne lange Suche.

Kurze Antworten auf häufige Fragen im Kurskontext. Ergänzbar nach Bedarf.

- Wie installiere ich das .NET SDK?
    - Lade es von https://dotnet.microsoft.com/download herunter und folge dem Installer. Danach in der Konsole „dotnet
      --info“ prüfen.

- Welche .NET‑Version nutzen wir?
    - Im Kurs nutzen wir **.NET 10**. Prüfe mit `dotnet --version` oder `dotnet --list-sdks`, ob eine `10.0...` Version
      installiert ist.

- Visual Studio oder Rider oder VS Code?
    - Für den Kurs ist **Visual Studio 2026 Community** empfohlen. Rider oder VS Code gehen zum Nachschlagen, aber die
      Unterrichtsbeispiele und WinForms-Aufgaben orientieren sich an Visual Studio 2026.

- Unterschied zwischen Klasse und Objekt?
    - Die Klasse ist der Bauplan (Typ), das Objekt ist die konkrete Instanz dieses Typs zur Laufzeit.

- Was ist der Unterschied zwischen ref und out in C#?
    - Beide übergeben Referenzen. „out“ verlangt, dass die Methode den Wert setzt; „ref“ verlangt, dass der Wert vorher
      initialisiert wurde.

- Wie benenne ich Branches in Git?
    - Kurz und aussagekräftig, z. B. feature/login‑form, fix/validation, docs/readme.

- Wie löse ich Merge‑Konflikte?
    - Konfliktstellen in den Dateien manuell entscheiden, Dateien speichern, dann „git add <datei>“ und „git commit“
      ausführen.

- Ich habe versehentlich etwas gelöscht – was tun?
    - „git status“ prüfen, ggf. „git restore <datei>“ für Arbeitskopie oder „git revert <commit>“ für Commits nutzen.

- Wo finde ich Spickzettel (Cheatsheets)?
    - In der Sidebar unter „Cheatsheets“ (C#, Git, LINQ, WinForms, Testing …).

- Wie starte ich ein WinForms‑Projekt?
    - Via Visual Studio: Neu → Neues Projekt → „Windows Forms App” wählen, Name vergeben, Erstellen klicken.
    - Via Kommandozeile: „dotnet new winforms -n MyWinApp” erstellen und „dotnet run” starten (siehe Cheatsheet WinForms).
