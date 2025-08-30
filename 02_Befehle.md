# 🛠 Tools im Detail

In diesem Abschnitt findest du **alle Skripte von se-tools** mit Beschreibung, Parametern und Beispielen.

---

## 📦 1) `newproject`

**Beschreibung:**  
Erstellt ein **neues Git-Repository** lokal und auf GitHub.  
Initialisiert die Standardstruktur und führt den ersten Commit & Push aus.

**Syntax:**  
```bash
newproject <projektname>
```

**Parameter:**  
- `<projektname>` – Name des neuen Repositories (Pflichtfeld).

**Beispiel:**  
```bash
newproject my-app
```

**Ablauf:**  
1. Lokalen Ordner `<projektname>` erstellen  
2. Git initialisieren (`git init`)  
3. Remote Repo bei GitHub anlegen (via GitHub CLI `gh`)  
4. Erste Dateien hinzufügen (README, ggf. Template)  
5. Erster Commit & Push

---

## 🚀 2) `projectnew`

**Beschreibung:**  
Wie `newproject`, zusätzlich mit **Metadaten-Integration** über Supabase (Edge Function).  
Kann automatisch Einträge in einer Projektdatenbank erzeugen.

![angelegte Beispiel-Projekte](images/projekte.png)

**Syntax:**  
```bash
projectnew <projektname>
```

**Parameter:**  
- `<projektname>` – Name des Projekts (Pflichtfeld).

**Beispiel:**  
```bash
projectnew frontend-dashboard
```

**Besonderheiten:**  
- Fragt beim Start interaktiv nach:  
  - Login (E-Mail + Passwort wie im Frontend)  
  - Status (Default: geplant)  
  - Team-Mitglieder (frei Text, optional)  
  - Beschreibung (optional)  
  - Fälligkeitsdatum (Default = aktuelles Datum + 30 Tage)  
- Legt automatisch ein GitHub-Repo an (Template + Push)  
- Erstellt Projekteintrag + ersten Meilenstein in Supabase über Edge Function

## Ergebnis eines angelegten Projektes in der Detailansicht:
![Meta-Daten](images/meta.png)

> 🚨 **Wichtig:**  
> Unbedingt zuerst im Frontend registrieren und den Verifizierungslink in der Mail bestätigen, sonst schlägt der Login fehl!

---

## 📤 3) `pushrepo`

**Beschreibung:**  
Commitet und pusht **alle Änderungen** des aktuellen Repositories in einem Schritt.

**Syntax:**  
```bash
pushrepo
```

**Ablauf:**  
1. Alle Änderungen (`git add -A`)  
2. Commit mit generierter Nachricht (Datum/Uhrzeit)  
3. Push auf den aktuellen Branch

**Beispielausgabe:**  
```plaintext
[main abc1234] Auto-Commit am 2025-08-14 12:34
 3 files changed, 45 insertions(+)
```

---

## 🔀 4) `merge-main`

**Beschreibung:**  
Merged den aktuellen Branch in `main` und pusht ihn.

**Syntax:**  
```bash
merge-main
```

**Typische Nutzung:**  
Nach Abschluss einer Feature-Entwicklung, um Änderungen in den Hauptbranch zu übernehmen.

---

## 🔀 5) `merge-test`

**Beschreibung:**  
Merged den aktuellen Branch in `test` und pusht ihn.

**Syntax:**  
```bash
merge-test
```

**Nutzung:**  
Für Test-Deployments oder QA-Umgebungen.

---

## ❌ 6) `deleterepo`

**Beschreibung:**  
Löscht ein lokales Repository (mit Sicherheitsabfrage).  
Optional kann auch das Remote-Repository auf GitHub gelöscht werden.

**Syntax:**  
```bash
deleterepo <projektname>
```

**Parameter:**  
- `<projektname>` – Name des zu löschenden Repositories.

**Sicherheitsmaßnahmen:**  
- Doppelte Bestätigung bevor der Löschvorgang startet  
- Achtung: **Nicht wiederherstellbar!**

---

## 📋 Übersichtstabelle aller Befehle

| Befehl       | Beschreibung | Parameter | Beispiel |
|--------------|--------------|-----------|----------|
| `newproject` | Neues lokales & Remote-Repo erstellen | `<name>` | `newproject my-app` |
| `projectnew` | Neues Repo + Supabase-Eintrag | `<name>` | `projectnew dashboard` |
| `pushrepo`   | Commit & Push in einem Schritt | – | `pushrepo` |
| `merge-main` | Merge in `main` | – | `merge-main` |
| `merge-test` | Merge in `test` | – | `merge-test` |
| `deleterepo` | Lokales Repo löschen | `<name>` | `deleterepo old-app` |

---

## 🧩 Eigene Skripte hinzufügen

1. Neues Skript im `se-tools`-Ordner anlegen:  
```bash
touch meinbefehl.sh
chmod +x meinbefehl.sh
```
2. Funktionalität implementieren (z. B. Bash-Logik, Git-Befehle, API-Aufrufe).  
3. Testen & ins Repo committen.

---

💡 **Tipp:**  
- Halte Skripte **modular**, um sie leicht warten zu können.  
- Nutze Funktionen in Bash, um wiederkehrende Code-Teile zu vermeiden.

---

-> weiter mit [Integration](03_Integration)
