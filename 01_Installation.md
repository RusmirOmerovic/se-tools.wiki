# 🔧 Installation & Setup

**se-tools** ist ein Satz von **Bash-Skripten**, die wiederkehrende Aufgaben automatisieren (z. B. neues Repo anlegen, pushen, Branches mergen, Repos löschen).  
Diese Anleitung bringt dich in <5 Minuten startklar.

---

## ✅ Voraussetzungen

- **Git** installiert (`git --version`)
- **macOS / Linux** Shell (zsh/bash). Unter Windows: WSL2 empfohlen.
- GitHub-Account + **personal access token** (für private Repos/Automatisierung)
- Optional (empfohlen): **GitHub CLI `gh`** für vereinfachte Auth

> 💡 Tipp: Richte Git-Benutzerdaten einmalig ein:
```bash
git config --global user.name  "Dein Name"
git config --global user.email "dein@mail.tld"
```

---

## 1) Repository klonen

```bash
git clone https://github.com/RusmirOmerovic/se-tools.git
cd se-tools
```

---

## 2) Ausführungsrechte setzen

```bash
chmod +x *.sh
```

---

## 3) (Optional) Globale Nutzung aktivieren

So kannst du die Befehle **von überall** ausführen:

```bash
# z. B. in ~/.zshrc oder ~/.bashrc einfügen:
export PATH="$PATH:/ABSOLUTER/PFAD/zu/se-tools"

# Konfiguration neu laden:
source ~/.zshrc   # oder: source ~/.bashrc
```

> ✅ Test: `echo $PATH` – prüfe, ob dein se-tools Pfad enthalten ist.

---

## 4) (Optional) Umgebungsvariablen (.env)

Einige Skripte (z. B. `projectnew`) können Zusatzinfos brauchen, die du zentral ablegst.  
Lege **.env** im se-tools Ordner an (wird von deinen Skripten gelesen, falls vorgesehen):

```env
# Beispiel-Variablen (nur falls von deinen Skripten genutzt)
GITHUB_USERNAME=dein-github-name
GITHUB_TOKEN=ghp_xxx            # Token mit passenden Rechten (repo)
EMAIL=student@example.com       # Wird z. B. für Metadaten genutzt
SUPABASE_URL=https://...        # Nur falls relevant für deine Workflows
SUPABASE_SERVICE_ROLE=...       # Nur falls relevant
```

> 🔐 **Sicherheit:** .env niemals committen. Halte Tokens strikt privat.

---

## 5) GitHub-Authentifizierung (falls benötigt)

**Variante A – GitHub CLI (empfohlen):**
```bash
gh auth login
# GitHub.com → HTTPS → Browser-Login folgen
```

**Variante B – ohne gh:**  
Erstelle einen **Personal Access Token** (classic oder fine-grained) mit **repo**-Rechten und speichere ihn als `GITHUB_TOKEN` in deiner `.env` oder nutze ihn interaktiv, wenn ein Skript danach fragt.

---

## 6) Erster Schnelltest

1) Wechsle in einen beliebigen Projektordner oder bleib in `se-tools`.  
2) Führe den Push-Helfer aus (zeigt i. d. R. Projektinfos/Usage an):

```bash
pushrepo
```

Wenn eine **Usage/Info-Ausgabe** erscheint (oder du in einem Git-Repo bist und der Push-Flow startet), ist alles korrekt eingerichtet.

---

## 7) Typischer Workflow (Beispiel)

```mermaid
flowchart LR
A[Developer] -->|newproject <name>| B[Repo lokal erstellen]
B --> C[Remote Repo auf GitHub]
C --> D[Erster Commit & Push]
D --> E[Nutzung: pushrepo / merge-main / merge-test]
E --> F[Repo verwalten: deleterepo]
```

---

## 8) Häufige Stolpersteine

| Problem | Ursache | Lösung |
|---|---|---|
| `command not found: projectnew` | Pfad zu `se-tools` nicht im `$PATH` | Pfad hinzufügen (Schritt 3), Terminal neu laden |
| `Permission denied` | Skripte nicht ausführbar | `chmod +x *.sh` |
| Auth-Fehler zu GitHub | Token fehlt/zu wenig Rechte | Token mit `repo`-Scope erstellen, `gh auth login` nutzen |
| Push schlägt fehl | kein Git-Repo im aktuellen Ordner | `git init` oder ins Projektverzeichnis wechseln |

---

## 9) Update von se-tools

```bash
cd /PFAD/zu/se-tools
git pull
chmod +x *.sh   # falls neue Skripte hinzugekommen sind
```

> 💡 Empfehlung: `se-tools` als **Git-Submodule** oder als **globalen Tools-Ordner** verwalten, damit Teams konsistent dieselben Skripte nutzen.

---

## 10) Nächste Schritte

- Lies **[Tools im Detail](Befehlsübersicht)** für die komplette Befehlsreferenz:
  - `newproject` – erstellt lokales/remote Repo + Initialkonfiguration
  - `projectnew` – wie `newproject`, zusätzlich mit Metadaten/Automatisierung
  - `pushrepo` – commit & push in einem Rutsch
  - `merge-main` / `merge-test` – Merging-Utilities für Branch-Strategien
  - `deleterepo` – Repo/Ordner aufräumen/löschen (mit Sicherheitsabfrage)
