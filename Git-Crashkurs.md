# Git – Crashkurs

> **Label:** Nachschlagen / Üben  
> **Ziel:** Du kannst ein Repository erstellen, Änderungen committen und mit einem Remote-Repository arbeiten.

Git ist ein Versionskontrollsystem. Es speichert die Geschichte deines Codes – du kannst jederzeit zu einem früheren Stand zurück.

---

## 1. Grundkonzepte

| Begriff | Bedeutung |
|---|---|
| **Repository (Repo)** | Ordner, dessen Geschichte Git verfolgt |
| **Commit** | Gespeicherter Snapshot des aktuellen Zustands |
| **Branch** | Entwicklungszweig – unabhängige Linie von Commits |
| **Remote** | Eine Kopie des Repos auf einem Server (z. B. GitHub) |
| **Working Directory** | Die Dateien, die du gerade bearbeitest |
| **Staging Area** | Bereich für Änderungen, die du committen möchtest |

---

## 2. Erstes Repository anlegen

```bash
# Neues Repo im aktuellen Ordner initialisieren
git init

# Status prüfen (welche Dateien sind neu/geändert?)
git status

# Alle Dateien zur Staging Area hinzufügen
git add .

# Ersten Commit erstellen
git commit -m "Initial commit"
```

---

## 3. Typischer Arbeitsablauf

```bash
# 1. Dateien ändern (Code schreiben)

# 2. Status prüfen
git status

# 3. Änderungen zur Staging Area hinzufügen
git add DateiName.cs     # einzelne Datei
git add .                # alle geänderten Dateien

# 4. Commit erstellen
git commit -m "Beschreibung was geändert wurde"

# 5. Zum Remote pushen
git push
```

---

## 4. Mit GitHub arbeiten

```bash
# Vorhandenes Remote-Repo klonen
git clone https://github.com/user/repo.git

# Aktuelle Version vom Remote holen
git pull

# Eigene Commits hochladen
git push

# Remote-URL anzeigen
git remote -v
```

**Kurs-Fork aktualisieren:** `git pull` holt nur deinen Fork. Updates aus dem Original-Repository holst du mit
**Sync fork** auf GitHub oder mit `git fetch upstream` + `git merge upstream/main` – siehe
[GitHub Crashkurs](GitHub-Crashkurs).

---

## 5. Branches

```bash
# Alle Branches anzeigen
git branch

# Neuen Branch erstellen und wechseln
git switch -c feature/login-form

# Zu einem anderen Branch wechseln
git switch main

# Branch in main zusammenführen (zuerst zu main wechseln)
git switch main
git merge feature/login-form
```

Empfohlene Branch-Namen: `feature/`, `fix/`, `docs/` – kurz und aussagekräftig.

---

## 6. Häufige Befehle im Überblick

| Befehl | Was er tut |
|---|---|
| `git init` | Neues Repository erstellen |
| `git clone <url>` | Repository kopieren |
| `git status` | Geänderte Dateien anzeigen |
| `git add .` | Alle Änderungen stagen |
| `git commit -m "..."` | Commit erstellen |
| `git push` | Commits hochladen |
| `git pull` | Änderungen herunterladen |
| `git log --oneline` | Commit-Geschichte anzeigen |
| `git diff` | Änderungen anzeigen (vor dem Stagen) |
| `git restore <datei>` | Änderungen rückgängig machen |
| `git switch -c <name>` | Neuen Branch erstellen + wechseln |

---

## 7. Fehler rückgängig machen

```bash
# Unstaged Änderung einer Datei rückgängig machen
git restore DateiName.cs

# Datei aus der Staging Area entfernen (ohne Änderungen zu verlieren)
git restore --staged DateiName.cs

# Letzten Commit rückgängig machen (Änderungen bleiben erhalten)
git revert HEAD
```

---

## 8. .gitignore

Die Datei `.gitignore` listet Dateien und Ordner, die Git ignorieren soll:

```gitignore
# Build-Ausgaben
bin/
obj/

# Visual Studio
.vs/
*.user

# Sensitive Daten
appsettings.secrets.json
```

Eine fertige Vorlage für C#-Projekte findest du auf: [Gitignore-Vorlage](Gitignore-Vorlage)

---

## Merksatz

> `add` → stagen, `commit` → speichern, `push` → hochladen. Committe oft und mit klaren Nachrichten.
