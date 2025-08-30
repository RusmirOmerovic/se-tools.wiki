# 🔧 Installation & Setup

**se-tools** ist ein Satz von **Bash-Skripten**, die wiederkehrende Aufgaben automatisieren (z. B. neues Repo anlegen, pushen, Branches mergen, Repos löschen, Projekte in Supabase eintragen).  
Mit dieser Anleitung bist du in <10 Minuten einsatzbereit.

---

## ✅ Voraussetzungen

- **Git** installiert (`git --version`)  
- **GitHub CLI (`gh`)** installiert (`gh --version`)  
- **VS Code** (empfohlen, inkl. `code`-Befehl im PATH)  
- **GitHub Account** (kein Token mehr nötig – nur `gh auth login`)  

> 💡 Unter **Windows**: Git Bash oder WSL2 nutzen.  

---

## 1) Repository klonen & vorbereiten

```bash
git clone https://github.com/RusmirOmerovic/se-tools.git
cd se-tools
chmod +x ./*
```

---

## 2) Globale Nutzung aktivieren

Damit du `newproject`, `deleterepo` usw. von überall ausführen kannst:

```bash
echo 'export PATH="$HOME/se-tools:$PATH"' >> ~/.zshrc   # macOS/Linux
source ~/.zshrc
```

Unter **Windows (Git Bash)**:  

```bash
echo 'export PATH="$HOME/se-tools:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

---

## 3) Git konfigurieren

```bash
git config --global user.name  "Dein Name"
git config --global user.email "dein@mail.tld"
git config --global init.defaultBranch main
git config --global pull.rebase false
```

---

## 4) GitHub-Login

👉 Mit GitHub CLI einloggen:  

```bash
gh auth login
# GitHub.com → HTTPS → Login mit Browser
gh auth status
```

Damit ist die Verbindung hergestellt. Tokens musst du **nicht** mehr selbst verwalten. 🎉

---

## 5) Supabase Setup (für `projectnew`)

👉 Keine Secrets/Keys lokal mehr nötig.  
Stattdessen meldet sich jeder **User mit seinen eigenen Login-Daten** (E-Mail + Passwort wie im [Frontend](https://frontend-se-cyan.vercel.app)) an.  

**<span style="color: red;">-> unbedingt zuerst im Frontend registrieren und den Verifizierungslink in der Mail bestätigen!</span>**

Das Skript fragt diese beim Start automatisch ab und erstellt Projekte + Meilensteine via (Supabase-) Edge Function.

---

## 6) Erster Test

```bash
newproject testrepo
deleterepo testrepo
projectnew testprojekt   # mit Supabase-Integration
```

---

## 7) Typischer Workflow

```mermaid
flowchart LR
A[Developer] -->|newproject <name>| B[Repo lokal erstellen]
B --> C[Remote Repo auf GitHub]
C --> D[Erster Commit & Push]
D --> E[Option: projectnew <name> → Supabase-Eintrag]
E --> F[Nutzung: pushrepo / merge-main / merge-test]
F --> G[Repo verwalten: deleterepo]
```

---

## 8) Häufige Stolpersteine

| Problem | Ursache | Lösung |
|---|---|---|
| `command not found: projectnew` | Pfad zu `se-tools` nicht im `$PATH` | Pfad hinzufügen (Schritt 2), Terminal neu laden |
| `Permission denied` | Skripte nicht ausführbar | `chmod +x *.sh` |
| Auth-Fehler zu GitHub | Kein Login mit `gh` erfolgt | `gh auth login` ausführen |
| Push schlägt fehl | kein Git-Repo im aktuellen Ordner | `git init` oder ins Projektverzeichnis wechseln |
| Login zu Supabase schlägt fehl | falsche E-Mail oder Passwort | richtige Zugangsdaten eingeben, wie im Frontend |

---

## 9) Update von se-tools

```bash
cd se-tools
git pull origin main
chmod +x ./*
```

> 💡 Empfehlung: `se-tools` als **Git-Submodule** oder als **globalen Tools-Ordner** verwalten, damit Teams konsistent dieselben Skripte nutzen.

---

## 10) Nächste Schritte

- Lies **[Tools im Detail](02_Befehle)** für die komplette Befehlsreferenz:
  - `newproject` – erstellt lokales/remote Repo + Initialkonfiguration
  - `projectnew` – wie `newproject`, zusätzlich mit Supabase-Integration
  - `pushrepo` – commit & push in einem Rutsch
  - `merge-main` / `merge-test` – Merging-Utilities für Branch-Strategien
  - `deleterepo` – Repo/Ordner aufräumen/löschen (mit Sicherheitsabfrage)
