# 🔧 Installation & Setup

**se-tools** ist ein Satz von **Bash-Skripten**, die wiederkehrende Aufgaben automatisieren (z. B. neues Repo anlegen, pushen, Branches mergen, Repos löschen, Projekte in Supabase eintragen).  
Mit dieser Anleitung bist du in <10 Minuten einsatzbereit.

---

## ✅ Voraussetzungen

- **Git** installiert (`git --version`)  
- **GitHub CLI (`gh`)** installiert (`gh --version`)  
- **VS Code** (empfohlen, inkl. `code`-Befehl im PATH)  
- **GitHub Account** + Token (Scopes: `repo`, `workflow`, `delete_repo`)  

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

## 4) GitHub-Login & Token

👉 Mit GitHub CLI einloggen:  

```bash
gh auth login
# GitHub.com → HTTPS → Login mit Browser
gh auth status
```

Beim **ersten Start von `newproject`** wird ein **Token abgefragt**  
und sicher gespeichert (Keychain/Credential Store).  

---

## 5) Supabase Setup (nur für `projectnew` nötig)

Hier unterscheidet sich die Plattform:  

### 🔹 macOS (Keychain)
```bash
security add-generic-password -a "$USER" -s "SUPABASE_URL" -w "https://<your>.supabase.co"
security add-generic-password -a "$USER" -s "SUPABASE_SERVICE_ROLE" -w "<SERVICE_ROLE_JWT>"
```

### 🔹 Linux (Secret Service, GNOME/KDE)
```bash
printf %s "https://<your>.supabase.co" | secret-tool store --label='se-tools' service SUPABASE_URL account "$USER"
printf %s "<SERVICE_ROLE_JWT>"        | secret-tool store --label='se-tools' service SUPABASE_SERVICE_ROLE account "$USER"
```

### 🔹 Windows (PowerShell / Credential Manager)
```powershell
# URL
$v='https://<your>.supabase.co'
New-Item -ItemType Directory -Force $env:APPDATA\se-tools | Out-Null
$sec=ConvertTo-SecureString $v -AsPlainText -Force
$enc=$sec|ConvertFrom-SecureString
Set-Content $env:APPDATA\se-tools\SUPABASE_URL.txt $enc

# SERVICE_ROLE
$v='<SERVICE_ROLE_JWT>'
$sec=ConvertTo-SecureString $v -AsPlainText -Force
$enc=$sec|ConvertFrom-SecureString
Set-Content $env:APPDATA\se-tools\SUPABASE_SERVICE_ROLE.txt $enc
```

👉 Nur der **Admin** setzt diese Keys.  
➡️ Das wird mit dem Befehl 

```
setup-supabase-secrets
```

durch ein Skript im Terminal abgefragt und plattformabhängig sicher gespeichert.
👉 **User** müssen sich nur mit ihrer E-Mail registrieren (im Frontend) und diese beim Ausführen von `projectnew` angeben.  

---

## 6) Erster Test

```bash
newproject testrepo
deleterepo testrepo
projectnew testprojekt   # mit Supabase-Anbindung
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
| Auth-Fehler zu GitHub | Token fehlt/zu wenig Rechte | Token mit `repo`-Scope erstellen, `gh auth login` nutzen |
| Push schlägt fehl | kein Git-Repo im aktuellen Ordner | `git init` oder ins Projektverzeichnis wechseln |
| `.env-Datei fehlt` bei `projectnew` | Supabase-Keys nicht gesetzt | siehe Schritt 5 |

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
