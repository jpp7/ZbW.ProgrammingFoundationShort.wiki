# Schnellstart: Windows‑Entwicklungsrechner mit Chocolatey (ohne Docker)

> **Label:** Nachschlagen / Setup  
> Nutze diese Seite, wenn du deine Entwicklungsumgebung einrichtest oder ein Werkzeug nicht mehr findest.


Diese Anleitung richtet euren Windows‑Rechner mit **Chocolatey** ein, damit wir im Unterricht sofort loslegen können.  
Alles wird per **PowerShell (Administrator)** installiert. **Docker ist bewusst nicht Teil dieses Guides.**

## Inhalt

Wir installieren und erklären kurz:

- **Chocolatey** und **Chocolatey GUI**
- **.NET SDK 8** und **.NET SDK 9**
- **Visual Studio Code**
- **Notepad++**
- **Visual Studio 2022 Community** (freie Version)
- **Git** und **GitExtensions**
- *Optional:* **JetBrains Rider** (nicht‑kommerziell gratis)

> **Voraussetzungen**
> - Windows 10/11
> - Stabile Internetverbindung
> - 20–30 GB freier Speicher (hauptsächlich für Visual Studio)
> - PowerShell als **Administrator**

---

## 1) Chocolatey installieren

**PowerShell als Administrator öffnen** und folgenden Befehl **genau so** ausführen:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; `
[System.Net.ServicePointManager]::SecurityProtocol = `
[System.Net.ServicePointManager]::SecurityProtocol -bor 3072; `
iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
```

**Prüfen:**

```powershell
choco -v
```

### Chocolatey GUI (optional, aber praktisch)

**Was ist das?** Eine grafische Oberfläche für Chocolatey: Pakete suchen, installieren, updaten, entfernen.  
**Warum installieren?** Wer lieber klickt als tippt, kommt damit schneller zurecht.  
**Installation:**

```powershell
choco install chocolateygui -y
```

Nach der Installation findet ihr **Chocolatey GUI** im Startmenü.

---

## 2) Entwickler‑Tools installieren

> Die folgenden Befehle könnt ihr einzeln ausführen oder weiter unten als **Gesamtskript**.  
> Jede Installation läuft **silent** und bestätigt automatisch (`-y`).

### .NET SDK 8 und .NET SDK 9

**Was ist das?** Compiler, Tools und Templates für .NET‑Projekte.  
**Warum beide?** Wir nutzen **.NET 8 (LTS)** für Stabilität und **.NET 9** für aktuelle Features und Tests.

```powershell
choco install dotnet-8.0-sdk -y
choco install dotnet-9.0-sdk -y
```

**Check:**

```powershell
dotnet --list-sdks
```

### Visual Studio Code

**Was ist das?** Schlanker Editor mit vielen Erweiterungen.  
**Wofür?** Schnell Code lesen, kleine Projekte, Markdown, Git‑Operations, Terminal.

```powershell
choco install vscode -y
```

**Empfohlene Erweiterungen (in VS Code öffnen, Strg+Shift+X):**

- C# Dev Kit
- C#

### Notepad++

**Was ist das?** Leichter Texteditor.  
**Wofür?** Logs prüfen, Konfigurationsdateien editieren, schnelle Edits ohne IDE‑Overhead.

```powershell
choco install notepadplusplus -y
```

### Visual Studio 2022 Community

**Was ist das?** Vollwertige IDE für .NET/Windows/ASP.NET.  
**Wofür?** Grössere Projekte, Designer, Debugging, Profiler.  
**Installation:**

```powershell
choco install visualstudio2022community -y
```

**Empfohlene Workloads:**

```powershell
choco install visualstudio2022-workload-manageddesktop -y   # .NET Desktop Development
choco install visualstudio2022-workload-netweb -y           # ASP.NET und Webentwicklung
```

> Hinweis: Visual Studio kann einen **Neustart** verlangen. Erst alles installieren, dann neu starten.

### Git

**Was ist das?** Verteiltes Versionskontrollsystem.  
**Wofür?** Code verwalten, Änderungen nachverfolgen, zusammenarbeiten.

```powershell
choco install git -y
```

**Check:**

```powershell
git --version
```

### GitExtensions

**Was ist das?** Grafische Oberfläche für Git.  
**Wofür?** Branches, Commits, Rebase, Merge übersichtlich per GUI.

```powershell
choco install gitextensions -y
```

### JetBrains Rider (optional)

**Was ist das?** Moderne .NET‑IDE.  
**Lizenz:** Für **nicht‑kommerzielle Nutzung** gratis.  
**Installation (direkt):**

```powershell
choco install jetbrains-rider -y
```

**Alternative:** **JetBrains Toolbox** per Chocolatey installieren und darüber Rider verwalten:

```powershell
choco install jetbrainstoolbox -y
```

---

## 3) Alles in einem Rutsch (Skript, ohne Docker)

Kopiert das folgende Skript komplett in eine **Admin‑PowerShell**.  
Es installiert Chocolatey (falls nötig) und alle Tools. Rider ist optional und auskommentiert.

```powershell
# Chocolatey installieren, falls noch nicht vorhanden
if (-not (Get-Command choco -ErrorAction SilentlyContinue)) {
  Set-ExecutionPolicy Bypass -Scope Process -Force
  [System.Net.ServicePointManager]::SecurityProtocol = `
    [System.Net.ServicePointManager]::SecurityProtocol -bor 3072
  iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
}

# Pakete definieren
$packages = @(
  'dotnet-8.0-sdk',
  'dotnet-9.0-sdk',
  'vscode',
  'notepadplusplus',
  'visualstudio2022community',
  'visualstudio2022-workload-manageddesktop',
  'visualstudio2022-workload-netweb',
  'git',
  'gitextensions',
  'chocolateygui'
  # Optional:
  # 'jetbrains-rider'
  # oder via Toolbox:
  # 'jetbrainstoolbox'
)

# Installation
foreach ($p in $packages) {
  choco install $p -y --no-progress
}

# Checks
Write-Host "`nInstallierte .NET SDKs:"
dotnet --list-sdks

Write-Host "`nGit Version:"
git --version
```

---

## 4) Nachkontrolle und erste Schritte

```powershell
dotnet --list-sdks
code --version
git --version
```

- **VS Code** starten, „C# Dev Kit“ und „C#“ Erweiterungen installieren.
- **Visual Studio** starten, Workloads prüfen (nachinstallieren, falls nötig).
- **GitExtensions** mit eurem GitHub/Git‑Account verbinden.

---

## 5) Pflege und Updates

- Einzelnes Paket aktualisieren:
  ```powershell
  choco upgrade <paketname> -y
  ```
- Alles aktualisieren:
  ```powershell
  choco upgrade all -y
  ```

---

## 6) Hinweise zu Docker

**Docker lassen wir hier bewusst weg.** Für Einsteiger führt Docker oft zu Zusatzproblemen (Hyper‑V/Wsl2, Images,
Netzwerk).  
Wenn wir Docker später brauchen, gibt es eine eigene, separate Anleitung.


