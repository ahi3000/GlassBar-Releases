<div align="center">

# GlassBar

**Ein schwebendes Glas-Dock als Ersatz für die Windows-11-Taskleiste.**
Apps, Musik, Wetter, Kalender, Widgets und Claude Code in einer Leiste, deren Akzentfarbe sich nach dem laufenden Albumcover richtet.

[English](../README.md) · **Deutsch**

[![Release](https://img.shields.io/github/v/release/ahi3000/GlassBar-Releases?style=flat-square&color=F26D6D&label=version)](https://github.com/ahi3000/GlassBar-Releases/releases/latest)
![Platform](https://img.shields.io/badge/Windows%2011-0078D4?style=flat-square&logo=windows11&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-C%23-239120?style=flat-square)
![Sprachen](https://img.shields.io/badge/Deutsch%20%7C%20English-555?style=flat-square)

![GlassBar Übersicht](screenshots/hero.png)

</div>

---

## Was ist GlassBar?

GlassBar blendet die Windows-Taskleiste aus und setzt an ihre Stelle ein schwebendes Dock aus echtem Acrylglas. Das Dock reserviert seinen Platz wie die Taskleiste, maximierte Fenster enden also darüber. Es lässt sich an jeden Bildschirmrand und auf jeden Monitor setzen und schaltet per Mausrad zwischen drei Ansichten um: **Apps**, **Arbeitsbereiche** und **Player**.

Ein Klick auf ein Modul öffnet eine eigene Karte darüber: Kalender, Wetter, Schnelleinstellungen, Player oder Claude Code. Alles läuft lokal und ohne Adminrechte. Netzwerkzugriffe gibt es nur für Dienste, die du selbst einschaltest.

## Funktionen

| | |
|---|---|
| 🪟 **Taskleisten-Ersatz** | Laufende und angeheftete Apps mit Leuchten in ihrer Symbolfarbe, Fenster-Vorschau, Infobereich mit allen Tray-Symbolen und Store-Apps per AUMID |
| 🎵 **Player** | Mini-Player im Dock, großes Player-Panel mit Seek-Leiste, Audioausgabe, Spotify-Warteschlange, 4 Lieblingsalben oder -Playlists, Live-Songtexte (LRCLIB, optional) und Audio-Visualizer |
| 🌦️ **Wetter-Karte** | Himmel-Verlauf je nach Wetterlage, fallender Regen oder Schnee, Regen-Kurve für 24 Stunden, Hinweise auf Gewitter, Sturm, Frost und Hitze, 6 Tage mit Temperatur-Balken und mehrere Orte (Open-Meteo, kein API-Key) |
| 🗂️ **Arbeitsbereiche** | Fenster-Layouts speichern und mit Strg+Alt+1–9 wiederherstellen |
| 🤖 **Claude Code** | Status laufender Sitzungen im Dock, Meldung bei fertiger Antwort, Freigaben direkt im Dock beantworten, Tokens und ca. Kosten pro Sitzung, letzte Sitzungen und Schnell-Prompt (Strg+Alt+C) für eine neue Sitzung |
| 🔔 **Benachrichtigungen** | Windows-Benachrichtigungen nach App gruppiert, verwerfen oder alle löschen, Zähler am App-Symbol im Dock |
| 📸 **Bildschirmfotos** | Bereich (Strg+Alt+S), Bildschirm oder Fenster als PNG und in die Zwischenablage, Verlauf mit Vorschau, Texterkennung (Windows-OCR, lokal) |
| 📝 **Schnellnotizen** | Strg+Alt+N öffnet überall ein Eingabefenster, Notizen mit Terminen verknüpfen, Hinweis in Kalender-Karte und Notch, Erinnerung 5 Minuten vorher |
| 🏠 **Smart Home** | Home Assistant: Lichter mit Helligkeit, Schalter, Szenen, Skripte, Rollos, Sensoren und Thermostate; Token DPAPI-verschlüsselt |
| 🧩 **Widgets** | Systemmonitor (mit CPU-, GPU- und RAM-Modell und den größten Verbrauchern), Netzwerk, Zwischenablage, Pomodoro, Notizen, Downloads, Papierkorb, Mikrofon & Kamera, Geräte-Akku, Weltuhr, Bildschirmzeit, Farbpipette, GitHub, Dienste und Kurse |
| 🛠️ **Eigene Widgets** | Ordner mit `widget.json` + beliebigem Skript (PowerShell, Python …), URL oder Datei – wird zum Dock-Modul mit Karte, mit eigenen Einstellungsfeldern, vier Vorlagen und Live-Neuladen. [Anleitung](EigeneWidgets.md) |
| 🎨 **Design-Studio** | 17 Vorlagen (dunkel und hell), eigene Farben mit zweiter Akzentfarbe als Verlauf, Akzent-Schimmer, Ecken, Rahmen, Kanten, Schatten, Körnung, Symbolabstand, Dock-Höhe und Schrift; als Datei exportieren und importieren |
| 💊 **Notch-Modus** | Schmale Pille oben (links, mittig oder rechts), die bei Maus, Strg + Maus oder Klick mit Musik, Wetter, Termin und Claude aufklappt, mit Live-Aktivitäten für Downloads, Timer, Claude Code und CI-Läufe |
| ⚙️ **Einstellungen** | Gruppierte Navigation, Live-Vorschau neben jeder Seite, die jede Änderung an einem Mini-Dock zeigt, Profile mit automatischem Umschalten (Akku, Netzteil, Monitore) |
| 📰 **Neuigkeiten** | Alle Versionen als Zeitleiste mit Suche, Vorschau auf ein bereitliegendes Update und Hinweis auf die Neuerungen nach jedem Update |
| 🛟 **Absturzschutz** | Ein Wächterprozess holt die Taskleiste zurück und startet GlassBar neu |

## Screenshots

### Fünf Looks aus dem Design-Studio
![Design-Vorlagen](screenshots/designs.png)

### Apps-Panel und Wetter-Karte
![Apps und Wetter](screenshots/apps-weather.png)

### Design-Studio
![Design-Studio](screenshots/design-studio.png)

### Einstellungen
![Einstellungen](screenshots/settings-overview.png)

### Neuigkeiten
![Neuigkeiten](screenshots/changelog.png)

### Widgets
![Widgets](screenshots/widgets.png)

### Arbeitsbereiche
![Arbeitsbereiche](screenshots/spaces.png)

### Meldungen und Lautstärke
![Toast und OSD](screenshots/toast-osd.png)

## Installation

**Am einfachsten:** unter **[Releases](https://github.com/ahi3000/GlassBar-Releases/releases/latest)** **`GlassBar-<Version>-setup.exe`** laden und doppelklicken. Keine Admin-Rechte, kein GitHub-Konto, keine .NET-Installation nötig – legt Startmenü-Einträge an, optional „Mit Windows starten“ und eine Deinstallation unter Windows-Einstellungen → Apps.

**Ohne Installation (Zip):**

| Datei | Für |
|---|---|
| `GlassBar-<Version>-win-x64-standalone.zip` | bringt .NET mit – läuft auf jedem Windows-11-PC (auch Arbeits-PCs ohne Admin-Rechte) |
| `GlassBar-<Version>-win-x64.zip` | kleiner, braucht die **[.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0)** |
| `…-win-arm64…` | dasselbe für Arm-PCs |

Entpacken, z. B. nach `%LOCALAPPDATA%\Programs\GlassBar`, und `GlassBar.exe` starten.

**Umzug von einem anderen PC:** dort Einstellungen → System → „Einrichtung übertragen“ → Exportieren, hier die Datei im Einrichtungs-Assistenten oder unter demselben Punkt wählen (Tokens werden nicht übertragen).

**Updates:** Einstellungen → System → automatische Update-Prüfung einschalten. GlassBar schaut dann alle 6 Stunden auf dieser Seite nach – ohne Konto – und installiert neue Versionen per Klick; deine Einstellungen in `%AppData%\GlassBar` bleiben erhalten.

**„Der Computer wurde durch Windows geschützt“:** GlassBar ist ein privates Projekt ohne kostenpflichtiges Signatur-Zertifikat. Windows kennt den Herausgeber deshalb nicht, und SmartScreen kann beim ersten Start warnen. Die Warnung ist berechtigt: Nur fortfahren („Weitere Informationen“ → „Trotzdem ausführen“), wenn die Datei von dieser Seite stammt und die Prüfsumme stimmt. SmartScreen selbst bitte eingeschaltet lassen. Auf verwalteten Arbeits-PCs kann der Start ganz gesperrt sein.

**Prüfsumme:** Zu jedem Download gibt es eine `.sha256`-Datei. Das Update prüft sie und installiert nichts, wenn sie fehlt oder nicht stimmt; einen Download von Hand prüfst du mit `Get-FileHash GlassBar-<Version>-setup.exe` und vergleichst mit dem Inhalt der Datei.

**Beenden:** Rechtsklick aufs Dock → „GlassBar beenden“ oder `GlassBar.exe --exit`. Die Taskleiste kommt dann zurück.
**Notfall:** `GlassBar.exe --restore-taskbar` holt die Windows-Taskleiste zurück, auch nach einem Absturz.
**Deinstallieren:** mit dem Setup über Windows-Einstellungen → Apps; sonst GlassBar beenden und den Programmordner löschen (für die Einstellungen zusätzlich `%AppData%\GlassBar`).

## Bedienung

| Aktion | Wie |
|---|---|
| Ansicht wechseln | Mausrad über der Dock-Mitte oder Tabs anklicken |
| Apps-Panel | Strg+Alt+D, darin Strg+K für die Suche (auch Rechner, Einheiten wie „5 km in mi“ und, wenn eingeschaltet, Währungen) |
| Player | Strg+Alt+P |
| Schnellnotiz | Strg+Alt+N |
| Fokus-Modus an/aus | Strg+Alt+F (Meldungen stumm, ruhiges Dock, Pomodoro), auch nach Zeitplan oder bei bestimmten Apps |
| Farbpipette | Strg+Alt+I, mit eingeschaltetem Widget |
| Bildschirmfoto (Bereich) | Strg+Alt+S, mit eingeschaltetem Widget |
| Claude Code: neue Sitzung | Strg+Alt+C, mit eingeschaltetem Claude-Modul |
| Original-Taskleiste kurz zeigen | Strg+Alt+B |
| Arbeitsbereich anwenden | Strg+Alt+1–9 |
| Kalender / Wetter | Klick auf Uhr bzw. Wetter-Modul |
| Schnellaktionen | Rechtsklick aufs Dock |

## Mehr

Eigene Widgets entwickeln: **[EigeneWidgets.md](EigeneWidgets.md)**. Alle Details zu Modulen, Datenablage und Fehlerbehebung stehen im **[Handbuch](Handbuch.md)**, die Versionsgeschichte unter **[Releases](https://github.com/ahi3000/GlassBar-Releases/releases)**.

## Datenschutz

- Keine Telemetrie. Ein Fehlerprotokoll gibt es nur, wenn du es einschaltest.
- Wetter (Open-Meteo), Songtexte (LRCLIB), Spotify, GitHub, Kurse, Währungskurse (EZB) und Smart Home senden erst etwas, wenn du das jeweilige Modul aktivierst.
- Das Spotify-Token und das Home-Assistant-Token werden mit Windows DPAPI verschlüsselt gespeichert.
- Bildschirmfotos, Texterkennung, Benachrichtigungen und Claude-Transkripte bleiben auf dem PC.

---

<div align="center">
<sub>Downloads eines privaten Projekts · Schrift Manrope unter SIL Open Font License</sub>
</div>
