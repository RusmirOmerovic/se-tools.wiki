# 🔗 Integration & Workflow

**se-tools** lässt sich flexibel in verschiedene Entwicklungs-Workflows integrieren.  
Die Skripte sind bewusst generisch gehalten, sodass sie in jedem Git/GitHub-basierten Projekt eingesetzt werden können.

---

## 📌 Typischer Einsatz im Projekt-Workflow

```mermaid
flowchart TD
    A[Idee / Projektstart] -->|newproject| B[Lokales Repo erstellen]
    B --> C[Remote Repo bei GitHub anlegen]
    C --> D[Initial Commit & Push]
    D --> E[Feature-Entwicklung]
    E -->|pushrepo| F[Änderungen committen & pushen]
    F -->|merge-test| G[Test-Branch aktualisieren]
    G -->|merge-main| H[Produktiv-Branch aktualisieren]
    H --> I[Projektabschluss oder nächste Iteration]
```

---

## 🚀 Beispielablauf

### 1. Neues Projekt starten
```bash
newproject my-app
```
Erstellt ein lokales & Remote-Repo, initialisiert Git und pusht den ersten Commit.

---

### 2. Arbeiten & Änderungen sichern
```bash
# Änderungen vornehmen...
pushrepo
```
Commitet & pusht alle Änderungen mit einer automatisch generierten Commit-Nachricht.

---

### 3. Test-Umgebung aktualisieren
```bash
merge-test
```
Merged den aktuellen Branch in `test` – nützlich für QA-Deployments.

---

### 4. Produktiv-Branch aktualisieren
```bash
merge-main
```
Merged in `main` und pusht – für Live-Deployments.

---

## 📦 Erweiterte Integration: `projectnew`

`projectnew` kombiniert die Repo-Erstellung mit **Metadaten-Verwaltung** (z. B. Eintrag in einer Supabase-Datenbank).  
Das ist besonders nützlich, wenn Projekte automatisch im Frontend-Dashboard sichtbar werden sollen.

**Beispiel:**
```bash
projectnew analytics-dashboard
```
Erstellt:
1. Lokales & Remote-Repo
2. Projekteintrag in verbundener Datenbank
3. Optional erste Meilensteine oder Metadaten

---

## ⚙️ Automatisierung mit CI/CD

In Verbindung mit **GitHub Actions** oder anderen CI/CD-Systemen kann `se-tools`:
- automatisch Tests auslösen (`pushrepo` / `merge-*`)
- Deployments starten
- Versionsstände dokumentieren

**Beispiel GitHub Actions Trigger (YAML):**
```yaml
on:
  push:
    branches:
      - main
      - test
```

---

## 🌍 Nutzung in Teams

- **Globaler Zugriff:** Pfad zu `se-tools` in `$PATH` setzen, sodass alle Teammitglieder dieselben Befehle nutzen können.
- **Git-Submodule:** `se-tools` als Submodule ins Projekt einbinden, um konsistente Versionen zu garantieren.
- **Erweiterbar:** Neue Skripte hinzufügen, um projektspezifische Automatisierungen abzubilden.

---

## 🛡 Best Practices

- Vor `merge-main` immer sicherstellen, dass Tests bestanden haben.
- `deleterepo` mit Vorsicht einsetzen – irreversibel!
- Regelmäßig `git pull` im `se-tools`-Ordner ausführen, um Updates zu erhalten.
- Variablen und Secrets niemals direkt im Skript hinterlegen – `.env` nutzen.

---

➡ Weiter zu **[Troubleshooting & FAQ](Troubleshooting)**
