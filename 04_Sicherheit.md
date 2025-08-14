# 🐞 Bekannte Fehler & Troubleshooting

Hier findest du eine Übersicht häufiger Probleme bei der Nutzung von **se-tools** und wie du sie behebst.

---

## ❌ `command not found`

**Ursache:**  
- Skripte liegen nicht im `$PATH`  
- Terminal wurde nach Installation nicht neu geladen

**Lösung:**  
1. Pfad zu `se-tools` in `.zshrc` oder `.bashrc` einfügen:
```bash
export PATH="$PATH:/ABSOLUTER/PFAD/zu/se-tools"
```
2. Shell neu laden:
```bash
source ~/.zshrc   # oder ~/.bashrc
```

---

## ❌ `Permission denied`

**Ursache:** Skripte sind nicht ausführbar.

**Lösung:**
```bash
chmod +x *.sh
```

---

## ❌ Authentifizierungsfehler bei GitHub

**Ursache:**  
- GitHub-Token fehlt oder hat nicht die richtigen Berechtigungen

**Lösung:**  
- Mit GitHub CLI einloggen:
```bash
gh auth login
```
- Oder neuen Personal Access Token mit **repo**-Rechten erstellen und als `GITHUB_TOKEN` in `.env` speichern.

---

## ❌ `fatal: not a git repository`

**Ursache:**  
- Du bist in keinem Git-Repository

**Lösung:**  
- Entweder ins bestehende Repo wechseln (`cd /pfad/zum/repo`)  
- Oder neues Repo anlegen:
```bash
git init
```

---

## ❌ Supabase-Fehler bei `projectnew`

**Ursache:**  
- Falsche oder fehlende `SUPABASE_URL` / `SUPABASE_SERVICE_ROLE`

**Lösung:**  
- `.env` prüfen und korrekte Werte eintragen  
- Internetverbindung sicherstellen

---

## 🛠 Weitere Tipps

- **Debug-Ausgabe aktivieren:** Skripte mit `bash -x script.sh` starten  
- **Letzten Commit rückgängig machen:**  
```bash
git reset --soft HEAD~1
```
- **Repo neu synchronisieren:**  
```bash
git fetch --all
git reset --hard origin/main
```

---

➡ Weiter zu **[06_Zukunftsideen & Erweiterungen](06_Zukunftsideen-Erweiterungen)**
