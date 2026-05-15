# 🚀 Git Crashkurs

> **Label:** Nachschlagen / Werkzeug  
> Diese Seite hilft dir bei Git, GitHub und typischen Repository-Fragen.

## 1. Grundlagen

- **Git** = Versionskontrollsystem, speichert Änderungen am Code und ermöglicht Zusammenarbeit
- **GitHub** = Plattform, um Git-Repositories online zu hosten und zu teilen
- **Repository (Repo)** = Projektordner mit Code + kompletter Historie

---

## 2. Setup

1. [Git installieren](https://git-scm.com/downloads)
2. GitHub-Account erstellen: [github.com](https://github.com)
3. Neues Repository auf GitHub anlegen → [Neues Repo erstellen](https://github.com/new)
    - Namen vergeben (z. B. `REPOTest`)
    - Optional: Beschreibung, privat/öffentlich
    - **Nicht** initialisieren mit Readme/License (sonst Konflikte beim ersten Push)
4. Git lokal konfigurieren:
   ```bash
   git config --global user.name "DeinName"
   git config --global user.email "deine@email.ch"
   ```

---

## 3. Neues Projekt starten (Branch `main`)

```bash
# Repo anlegen mit main als Standard-Branch
git init -b main

# Dateien hinzufügen
git add .

# Ersten Commit
git commit -m "Initial Commit"

# Remote hinzufügen (URL = GitHub-Repo)
git remote add origin https://github.com/USERNAME/REPOTest.git

# Hochladen
git push -u origin main
```

> ⚠️ Ältere Git-Version ohne `-b main`:
> ```bash
> git init
> git add .
> git commit -m "Initial Commit"
> git branch -M main
> git remote add origin https://github.com/USERNAME/REPO.git
> git push -u origin main
> ```

---

## 4. Typischer Workflow

```bash
# Änderungen vom Server holen
git pull

# Dateien vormerken
git add <Datei>      # oder "." für alle

# Commit erstellen
git commit -m "Änderung beschrieben"

# Pushen
git push
```

---

## 5. Branches (parallel entwickeln)

```bash
# Branch erstellen & wechseln
git checkout -b feature/neuesFeature

# Branch hochladen
git push -u origin feature/neuesFeature

# Zurück zu main
git checkout main
```

---

## 6. Zusammenarbeit

- **Pull Request (PR):** Änderungen von Branch → `main` mergen
- **Issues:** Aufgaben oder Bugs erfassen
- **Wiki/Readme:** Projektdokumentation

---

## 7. Häufige Fehler & Lösungen

- ❌ `error: src refspec master does not match any`  
  → Lösung: Branch heisst `main`, nicht `master`.  
  `git push -u origin main`

- ❌ `error: failed to push some refs`  
  → Lösung: Sicherstellen, dass ein Commit existiert (`git commit -m "init"`)  
  und die Remote-URL korrekt ist (`git remote -v`).

- ❌ `remote: Repository not found.`  
  → Lösung: Repo zuerst **auf GitHub anlegen** und URL exakt übernehmen.

- ❌ Authentifizierungsfehler  
  → GitHub verlangt **Personal Access Token** statt Passwort.

---

## 8. Wichtige Tipps

- Commit-Messages kurz & klar
- Regelmässig pushen, um Arbeit zu sichern
- Nicht direkt in `main` entwickeln → immer Feature-Branches nutzen
- `.gitignore` verwenden (z. B. `bin/`, `obj/`, `*.user` ignorieren)

---

## 9. Bestehendes Repository klonen

```bash
# Repo klonen
git clone https://github.com/USERNAME/REPO.git

# In Ordner wechseln
cd REPO

# Remote-URL prüfen
git remote -v
```

👉 Tipp:

- Mit SSH: `git@github.com:USERNAME/REPO.git` (SSH-Key vorher bei GitHub hinterlegen).
- Mit HTTPS + Token: Bei Aufforderung PAT statt Passwort eingeben.

---

## 10. Pull Request (PR) – Schritt für Schritt

```bash
# 1) Auf main wechseln und aktualisieren
git checkout main
git pull

# 2) Feature-Branch erstellen
git checkout -b feature/beschreibung

# 3) Änderungen, Tests, Commit
git add .
git commit -m "feat: kurze, klare Beschreibung"

# 4) Branch pushen
git push -u origin feature/beschreibung
```

Auf GitHub (Weboberfläche):

1. Zum Repo → „Compare & pull request“ → Titel & Beschreibung ausfüllen
2. Reviewer zuweisen, Checks abwarten, Kommentare abarbeiten
3. Merge (Squash oder normal), Branch optional löschen

👉 Konflikte:

- GitHub zeigt Konflikte an → lokal lösen:
  ```bash
  git checkout feature/beschreibung
  git fetch origin
  git merge origin/main   # Konflikte manuell lösen
  git add <gelöste-Dateien>
  git commit              # Merge-Commit
  git push
  ```
- Alternative: `git rebase origin/main` (nur wenn Team damit einverstanden ist)

---

## 🎥 Video-Empfehlung

[Git & GitHub Crashkurs für Anfänger (Deutsch, 2h)](https://www.youtube.com/watch?v=0fKg7e37bQE)


