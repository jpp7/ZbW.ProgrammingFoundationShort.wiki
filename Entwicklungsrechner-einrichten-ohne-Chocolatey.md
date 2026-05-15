# 💻 Windows-Entwicklungsrechner einrichten (ohne Docker, ohne Chocolatey)

> **Label:** Nachschlagen / Setup  
> Nutze diese Seite, wenn du deine Entwicklungsumgebung einrichtest oder ein Werkzeug nicht mehr findest.


Diese Anleitung richtet deinen Windows-Rechner für die Entwicklung mit **.NET 8/9**, **Visual Studio 2022**, **Git** und
**GitExtensions** ein.  
Sie ist bewusst einfach gehalten, damit Studierende im Unterricht ohne Zusatztools starten können.

---

## ⚙️ 1. Voraussetzungen

- Windows 10 oder 11 (64-Bit)
- Administratorrechte
- Internetverbindung
- Mindestens **20 GB** freier Speicherplatz

---

## 🧩 2. Installationen Schritt für Schritt

### **.NET SDK 8.0 (LTS) und 9.0 (aktuell)**

> Beide Versionen sind wichtig: .NET 8 (LTS) für stabile Projekte, .NET 9 für neueste Features.

🔗 **Downloads**

- [.NET 8 SDK (Windows x64)](https://dotnet.microsoft.com/en-us/download/dotnet/8.0)
- [.NET 9 SDK (Windows x64)](https://dotnet.microsoft.com/en-us/download/dotnet/9.0)

📋 **Prüfen nach der Installation**

```powershell
dotnet --list-sdks
```

---

### **Visual Studio 2022 Community**

> Vollwertige IDE für .NET-, Windows- und Web-Entwicklung.

🔗 **Download**  
[https://visualstudio.microsoft.com/vs/community/](https://visualstudio.microsoft.com/vs/community/)

**Wichtige Workloads bei der Installation auswählen:**

- ✅ .NET Desktop Development
- ✅ ASP.NET and Web Development

📋 **Nachkontrolle**
Visual Studio über Start Starten, ob Visual Studio korrekt registriert ist.

---

### **Git**

> Versionsverwaltung für deinen Code.

🔗 **Download**  
[https://git-scm.com/downloads](https://git-scm.com/downloads/Windows)

📋 **Prüfen**

```powershell
git --version
```

**Grundkonfiguration (einmalig ausführen):**

```powershell
git config --global user.name "Vorname Nachname"
git config --global user.email "deine.email@beispiel.ch"
```

---

### **GitExtensions**

> Grafische Oberfläche für Git – einfaches Committen, Mergen und Branch-Management.

🔗 **Download**  
[https://gitextensions.github.io/](https://gitextensions.github.io/)

Nach der Installation **GitExtensions starten** und unter **Settings → Checklist** alle Punkte grün prüfen.  
Wenn nicht, folgende Punkte kontrollieren:

| Punkt                     | Beschreibung            | Beispielbefehl                          |
|---------------------------|-------------------------|-----------------------------------------|
| **Git installiert**       | Git ist vorhanden       | `git --version`                         |
| **Benutzer konfiguriert** | Name und E-Mail gesetzt | `git config --global user.name`         |
| **Merge Tool**            | auf VS Code setzen      | `git config --global merge.tool vscode` |
| **Diff Tool**             | ebenfalls VS Code       | `git config --global diff.tool vscode`  |
| **SSH Client**            | OpenSSH verfügbar       | `where ssh`                             |
| **Sprache**               | English empfohlen       | –                                       |

💡 **VS Code als Merge- und Diff-Tool aktivieren:**

```powershell
git config --global merge.tool vscode
git config --global mergetool.vscode.cmd "code --wait $MERGED"
git config --global diff.tool vscode
git config --global difftool.vscode.cmd "code --wait --diff $LOCAL $REMOTE"
```

---

## 🧠 3. Nachkontrolle

| Tool          | Testbefehl                     |
|---------------|--------------------------------|
| .NET SDK      | `dotnet --list-sdks`           |
| Visual Studio | Startmenü → Visual Studio 2022 |
| Git           | `git --version`                |
| GitExtensions | Startmenü → Git Extensions     |

Wenn alles ohne Fehler startet, ist dein Entwicklungsrechner bereit.

---

## 🔗 4. Nützliche Links

| Tool                         | Link                                                                                                             |
|------------------------------|------------------------------------------------------------------------------------------------------------------|
| .NET 8 SDK                   | [https://dotnet.microsoft.com/en-us/download/dotnet/8.0](https://dotnet.microsoft.com/en-us/download/dotnet/8.0) |
| .NET 9 SDK                   | [https://dotnet.microsoft.com/en-us/download/dotnet/9.0](https://dotnet.microsoft.com/en-us/download/dotnet/9.0) |
| Visual Studio 2022 Community | [https://visualstudio.microsoft.com/vs/community/](https://visualstudio.microsoft.com/vs/community/)             |
| Git for Windows              | [https://git-scm.com/downloads](https://git-scm.com/downloads)                                                   |
| GitExtensions                | [https://gitextensions.github.io/](https://gitextensions.github.io/)                                             |

---


