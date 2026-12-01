# InTime

**Einfache Zeiterfassung für deinen Arbeitstag – direkt auf dem Desktop.**

InTime zeigt dir in einem kleinen Fenster, woran du gerade arbeitest und wie lange schon. Du klickst auf ein Projekt, sobald du die Tätigkeit wechselst, schreibst kurz dazu, was du gemacht hast – und am Ende des Tages siehst du im Bericht genau, wie viel Zeit in welches Projekt geflossen ist.

> InTime ist eine Neuentwicklung in Rust, inspiriert von [KeepTime](https://github.com/doubleSlashde/KeepTime) von doubleSlash.

---

## Inhalt

- [Was InTime kann](#was-intime-kann)
- [Installation](#installation)
- [So benutzt du InTime](#so-benutzt-du-intime)
- [Heimat-Anbindung](#heimat-anbindung)
- [Einstellungen](#einstellungen)
- [Deine Daten](#deine-daten)
- [Häufige Fragen](#häufige-fragen)
- [Geplant](#geplant)
- [Für Entwickler](#für-entwickler)

---

## Was InTime kann

- ⏱️ **Live-Zeitanzeige** – laufende Zeit des aktuellen Projekts, dazu die Gesamtzeit und die Arbeitszeit von heute (sekundengenau)
- 🗂️ **Projekte** mit eigener Farbe, Beschreibung und der Angabe, ob sie als Arbeitszeit zählen
- 📝 **Notizen** zu jeder Tätigkeit
- 🔁 **Zeit übertragen** – du hast vergessen umzuschalten? Buche die letzten Minuten einfach auf das neue Projekt
- 📊 **Tagesbericht** mit Kalender, farbiger Zeitleiste und Summen pro Projekt
- ✏️ **Einträge nachträglich bearbeiten**, löschen oder hinzufügen
- 📋 **Zusammenfassung kopieren** – zum Einfügen in Mails, Tickets oder Zeiterfassungssysteme
- 🔗 **Heimat-Anbindung** – Projekte aus Heimat übernehmen und Tageszeiten mit einem Klick übertragen
- 💾 **Automatisches Speichern** alle 15 Sekunden – auch bei einem Absturz geht praktisch nichts verloren
- 🌙 **Läuft auch über Nacht sauber** – Einträge werden um Mitternacht pro Tag aufgeteilt
- 🎨 **Anpassbare Farben** und Layout
- 📦 **Export und Import** deiner Daten als JSON-Datei
- 🔔 **Projektfarbe auf einen Blick** – Tray-Symbol und das Uhr-Symbol in der Taskleiste nehmen die Farbe des aktiven Projekts an

---

## Installation

> **Voraussetzung:** Windows 10 oder 11. Administratorrechte sind **nicht** nötig.

### Installieren

1. Öffne **PowerShell**: Drücke die `Windows`-Taste, tippe `PowerShell` und drücke Enter.
2. Kopiere diesen Befehl hinein und drücke Enter:

   ```powershell
   irm https://github.com/admirschwab/InTime/releases/latest/download/install.ps1 | iex
   ```

3. Beantworte die Fragen mit `j` (ja) oder `n` (nein) – oder drücke einfach Enter für die Vorgabe:
   - Verknüpfung auf dem Desktop anlegen? *(Vorgabe: nein)*
   - InTime beim Windows-Start automatisch öffnen? *(Vorgabe: ja)*
   - InTime jetzt starten? *(Vorgabe: ja)*

Fertig! InTime findest du ab jetzt im **Startmenü**.

Der Installer lädt die neueste Version von GitHub, legt alles in **`%LOCALAPPDATA%\InTime`** ab und trägt InTime unter *Einstellungen → Apps → Installierte Apps* ein.

> 💡 `irm` lädt das Installationsskript herunter, `iex` führt es aus. Du kannst dir das Skript vorher ansehen: [`installer/install.ps1`](installer/install.ps1).

### Aktualisieren

Einfach denselben Befehl noch einmal ausführen. Eine laufende InTime wird dabei sauber beendet – deine Daten bleiben erhalten.

### Deinstallieren

Wie die Installation – PowerShell öffnen und einfügen:

```powershell
irm https://github.com/admirschwab/InTime/releases/latest/download/uninstall.ps1 | iex
```

Alternativ ohne Befehl:

- **Startmenü → InTime → InTime deinstallieren**, oder
- **Einstellungen → Apps → Installierte Apps → InTime → Deinstallieren**

Der Uninstaller fragt, ob auch deine **Daten** gelöscht werden sollen. Vorgabe ist *nein* – dann bleiben Projekte und Zeiten erhalten und werden bei einer erneuten Installation automatisch wieder verwendet.

<details>
<summary><b>Für Fortgeschrittene: Optionen</b></summary>

```powershell
# Bestimmte Version installieren
& ([scriptblock]::Create((irm https://github.com/admirschwab/InTime/releases/latest/download/install.ps1))) -Version 0.2.0

# Ohne Rückfragen (nur die angegebenen Optionen werden umgesetzt)
& ([scriptblock]::Create((irm https://github.com/admirschwab/InTime/releases/latest/download/install.ps1))) -Silent -Autostart -DesktopShortcut

# Ohne Rückfragen deinstallieren (Daten bleiben erhalten bzw. mit -RemoveData alles löschen)
& ([scriptblock]::Create((irm https://github.com/admirschwab/InTime/releases/latest/download/uninstall.ps1))) -Silent
& ([scriptblock]::Create((irm https://github.com/admirschwab/InTime/releases/latest/download/uninstall.ps1))) -Silent -RemoveData
```

</details>

---

## So benutzt du InTime

### Das Hauptfenster

```
┌───────────────────┬──────────────────────────────┐
│ 🔍 Projekt suchen │ ● InTime          📊 ⚙  –  × │
│                   │                              │
│ ● Kundenprojekt   │ Kundenprojekt                │
│ ● Meetings        │ 01:23:45                     │
│ ● Pause           │ Heute 06:12:08 · Arbeit 05:40:02
│                   │ ┌──────────────────────────┐ │
│ + Neues Projekt   │ │ Was machst du gerade?    │ │
│                   │ └──────────────────────────┘ │
└───────────────────┴──────────────────────────────┘
```

- **Links** siehst du deine Projekte mit der heute darauf erfassten Zeit.
- **Rechts** siehst du das aktive Projekt, wie lange es schon läuft, und deine Gesamtzeit von heute.
- Das Fenster bleibt immer im Vordergrund. Du kannst es an einer freien Stelle anfassen und verschieben.

### Der typische Ablauf

1. **InTime starten** – es beginnt automatisch mit dem Standardprojekt (anfangs „Leerlauf“).
2. **Projekt anklicken**, sobald du mit einer Tätigkeit beginnst.
3. **Notiz eintippen**, was du gerade machst (wird automatisch gespeichert).
4. **Nächstes Projekt anklicken**, wenn du wechselst. Die Notiz wird beim alten Eintrag gespeichert und das Feld ist wieder leer.
5. Am Ende des Tages den **Bericht** (📊) öffnen.

### Projekte verwalten

- **Neues Projekt:** Klicke unten in der Liste auf **+ Neues Projekt**.
- **Rechtsklick auf ein Projekt** öffnet ein Menü:
  - **Wechseln mit Zeitübertrag…** – die letzten *n* Minuten werden schon diesem Projekt zugerechnet (Minuten eintippen, mit Enter bestätigen)
  - **Bearbeiten** – Name, Farbe, Beschreibung ändern
  - **Nach oben / Nach unten** – Reihenfolge ändern
  - **Löschen** – das Projekt verschwindet aus der Liste, bereits erfasste Zeiten bleiben im Bericht erhalten
- Das **Standardprojekt** wird beim Start automatisch ausgewählt und kann nicht gelöscht werden. Du kannst aber jedes andere Projekt zum Standard machen.
- Projekte, bei denen **„Zählt als Arbeitszeit“** nicht angehakt ist (z. B. Pause), werden im Bericht getrennt ausgewiesen.

### Tastenkürzel

| Kürzel | Funktion |
| --- | --- |
| `Strg + F` | Projektsuche fokussieren |
| `Enter` (in der Suche) | Zum ersten gefundenen Projekt wechseln |
| `Esc` | Suche leeren bzw. Dialog schließen |

### Der Tagesbericht

Über 📊 im Hauptfenster (oder Rechtsklick auf das Tray-Symbol → **Bericht**):

- **Kalender** links – Tage mit erfasster Zeit sind mit einem Punkt markiert.
- **Heute** – springt jederzeit zurück zum heutigen Tag und Monat.
- **Zeitleiste** – zeigt farbig, wann du woran gearbeitet hast. Fahre mit der Maus darüber für Details.
- **Projektliste** – Summe und Notizen pro Projekt. Klicke auf ein Projekt, um die einzelnen Einträge zu sehen, zu **bearbeiten** ✏️ oder zu **löschen** 🗑️. Welche Projekte auf- oder zugeklappt sind, merkt sich InTime – auch für andere Tage und beim nächsten Öffnen.
- **+ Eintrag** – nachträglich eine Zeit erfassen.
- **Kopieren** – kopiert eine Zusammenfassung des Tages in die Zwischenablage.

Der gerade laufende Eintrag ist mit **läuft** markiert und kann erst bearbeitet werden, wenn du das Projekt gewechselt hast.

---

## Heimat-Anbindung

InTime kann deine erfasste Arbeitszeit direkt nach [Heimat](https://heimat-software.com/) übertragen. InTime schreibt **nur** dann in Heimat, wenn du im Bericht auf **Übertragen** klickst.

### 1. Verbinden

1. Öffne **Einstellungen → Heimat API**.
2. Trage die **Heimat-URL** ein – die Adresse, unter der du Heimat im Browser öffnest (z. B. `https://heimat.deine-firma.de`).
3. Erstelle in Heimat ein persönliches **Zugangstoken** und füge es ein. Es wird verdeckt angezeigt, nur Anfang und Ende sind lesbar. InTime zeigt dir an, bis wann es gültig ist.
4. Klicke auf **Verbindung testen** und dann auf **Speichern**.

### 2. Projekte zuordnen

Klicke in den Heimat-Einstellungen auf **Zuordnung öffnen**:

- Wähle für jedes InTime-Projekt die passende **Heimat-Aufgabe**. Mehrere Projekte dürfen dieselbe Aufgabe nutzen – ihre Zeiten werden zusammengezählt.
- Oder klappe unten **Heimat-Aufgaben als neue Projekte anlegen** auf, hake Aufgaben an und klicke auf **… als Projekt anlegen** – InTime erstellt dann passende Projekte, die bereits zugeordnet sind.
- Arbeitszeit, die du nicht selbst buchst (z. B. weil HR sie bucht), markierst du im Projekt mit **Aus Heimat-Sync ausgenommen**. Sie zählt in InTime weiter als Arbeitszeit, taucht aber weder in der Zuordnung noch beim Übertragen auf.

Projekte ohne Zuordnung und Projekte, die nicht als Arbeitszeit zählen (z. B. Pause), werden nie übertragen.

### 3. Einen Tag übertragen

1. Öffne den **Bericht** für den gewünschten Tag und klicke auf **Heimat**.
2. Du siehst pro Heimat-Aufgabe, was in **InTime** erfasst und was in **Heimat** schon gebucht ist.
3. Passe bei Bedarf die **Zeit** (in 15-Minuten-Schritten, wie Heimat es verlangt) und die **Notiz** an. Vorausgewählt ist alles, was in Heimat fehlt oder um mindestens 15 Minuten abweicht.
4. Klicke auf **Übertragen**. Schon vorhandene Buchungen auf derselben Aufgabe an diesem Tag werden dabei ersetzt.
5. Mit **In Heimat öffnen ↗** prüfst du das Ergebnis direkt in Heimat.

> Aufgaben, die in Heimat eine Start- und Endzeit verlangen, werden nicht unterstützt – InTime bucht nur Dauern.

---

## Einstellungen

Über ⚙ im Hauptfenster:

| Bereich | Was du einstellen kannst |
| --- | --- |
| **Farben** | Hintergrund, Text und Hover-Farben – jederzeit auf Standard zurücksetzbar |
| **Darstellung** | Projektliste rechts statt links · Liste ausblenden, wenn die Maus das Fenster verlässt · Fensterposition merken · Bericht & Co. auf dem Bildschirm von InTime oder auf dem Hauptbildschirm öffnen |
| **Verhalten** | Beim Wechseln nach einer Notiz fragen (optional nur bei Arbeitsprojekten) · Vor dem Beenden nachfragen |
| **Heimat API** | Verbindung zu Heimat und Zuordnung der Projekte – siehe [Heimat-Anbindung](#heimat-anbindung) |
| **Daten** | Export und Import |

---

## Deine Daten

- Alles wird **lokal auf deinem PC** gespeichert. Ins Internet geht nur etwas, wenn du Zeiten nach [Heimat](#heimat-anbindung) überträgst.
- Alles liegt in einem Ordner: **`%LOCALAPPDATA%\InTime`**
  (Zum Öffnen `Windows + R` drücken, den Pfad einfügen und Enter drücken.)

  ```
  %LOCALAPPDATA%\InTime\
  ├── InTime.exe        Programm
  ├── uninstall.ps1     Uninstaller
  ├── install.json      Infos zur Installation (Version, Datum, Verknüpfungen)
  ├── data\intime.db    deine Projekte, Zeiten, Einstellungen und der Heimat-Zugang
  ├── logs\             Protokolldateien (hilfreich bei Fehlern)
  └── webview\          Zwischenspeicher der Oberfläche
  ```
- **Backup:** Einstellungen → Daten → **Exportieren** erzeugt eine JSON-Datei. Dein Heimat-Zugangstoken ist darin bewusst **nicht** enthalten.
- **Wiederherstellen:** Einstellungen → Daten → **Importieren**. ⚠️ Dabei werden *alle* aktuellen Daten ersetzt.
- Bei Updates von InTime bleiben deine Daten automatisch erhalten.

---

## Häufige Fragen

**Muss ich InTime vor dem Herunterfahren schließen?**
Nein. InTime speichert alle 15 Sekunden automatisch. Wird der PC einfach ausgeschaltet, fehlen höchstens diese Sekunden.

**Ich habe vergessen, das Projekt zu wechseln. Was nun?**
Rechtsklick auf das richtige Projekt → **Wechseln mit Zeitübertrag…** und die Minuten angeben. Oder später im Bericht den Eintrag bearbeiten.

**Wo ist das Fenster hin?**
Klicke auf das farbige InTime-Symbol unten rechts in der Taskleiste (ggf. unter dem Pfeil `^`) – oder starte InTime einfach noch einmal. Es läuft immer nur einmal, ein zweiter Start holt das vorhandene Fenster nach vorne.

**Was passiert, wenn InTime über Nacht läuft?**
Um Mitternacht wird der laufende Eintrag aufgeteilt, damit jeder Tag im Bericht seine eigenen Zeiten hat.

**Was passiert, wenn der PC gesperrt ist oder im Standby?**
Die Zeit läuft auf dem aktiven Projekt einfach weiter – wie bei einer Stoppuhr. Wechsle vor der Mittagspause also am besten auf „Pause“ oder korrigiere den Eintrag danach im Bericht.

**Warum kann ich ein Projekt nicht löschen?**
Das Standardprojekt kann nicht gelöscht werden. Markiere zuerst ein anderes Projekt als Standard.

---

## Geplant

- ⌨️ **Globales Tastenkürzel** – Projekt wechseln, ohne das Fenster zu suchen
- 🌐 **REST-API** für eigene Automatisierungen

Ideen oder Fehler gefunden? Erstelle gerne ein [Issue](../../issues).

---

## Für Entwickler

InTime basiert auf [Tauri 2](https://tauri.app) (Rust) mit einer Oberfläche in [Svelte 5](https://svelte.dev) + TypeScript. Daten liegen in einer SQLite-Datenbank.

### Voraussetzungen

- [Rust](https://rustup.rs) (stable, MSVC-Toolchain)
- [Node.js](https://nodejs.org) 20 oder neuer
- [Microsoft C++ Build Tools](https://visualstudio.microsoft.com/de/visual-cpp-build-tools/) („Desktopentwicklung mit C++“)
- WebView2 (bei Windows 10/11 bereits installiert)

### Befehle

```bash
npm install            # Abhängigkeiten installieren
npm run tauri dev      # App im Entwicklungsmodus starten (erster Start dauert einige Minuten)
npm run package        # Release-ZIP lokal bauen → release/InTime-windows.zip
npm run check          # TypeScript/Svelte prüfen
cd src-tauri && cargo test   # Backend-Tests
```

> **Hinweis:** InTime läuft immer nur einmal – beende eine installierte InTime, bevor du `npm run tauri dev` startest, sonst holt der Start nur das laufende Fenster nach vorne. Die Entwicklungsversion nutzt **dieselbe Datenbank** unter `%LOCALAPPDATA%\InTime`, Testeinträge landen also in deinen echten Zeiten.

### Projektstruktur

```
src/                    Oberfläche (Svelte)
  views/                Fenster: Haupt, Bericht, Einstellungen, Projekt, Heimat-Zuordnung
  components/           Kalender, Zeitleiste, Dialoge …
  lib/                  API-Aufrufe, Formatierung, Einstellungen
src-tauri/              Backend (Rust)
  src/repo.rs           Datenbanklogik (inkl. Tests)
  src/db.rs             Schema und Migrationen
  src/commands.rs       Schnittstelle zur Oberfläche
  src/windows.rs        Fenster und Tray-Symbol
  src/indicator.rs      Projektfarbe im Tray-Symbol
  src/paths.rs          Speicherorte unter %LOCALAPPDATA%\InTime
  src/heimat.rs         Heimat-API-Client und Tagesabgleich (inkl. Tests)
  app-icon.svg          Vorlage für das App-Icon (npx tauri icon src-tauri/app-icon.svg)
installer/              PowerShell-Installer und -Uninstaller
scripts/package.mjs     Packt Exe und Uninstaller zur Release-ZIP
.github/workflows/      Automatische Prüfung und Builds
```
