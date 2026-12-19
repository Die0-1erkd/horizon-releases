<p align="center">
  <img src="screenshots/logo.png" alt="Horizon" width="96">
</p>

# Horizon

**Alle deine Spiele in einem Launcher: sauber, schnell und mit Game Boost.**

[Download](../../releases/latest) · [Alle Versionen](../../releases)

![Horizon Startseite: das ausgewählte Spiel in voller Grafik mit Spielen-Knopf und der Reihe der zuletzt gespielten Spiele](screenshots/home.png)

## Was ist Horizon?

Horizon ist ein kostenloser Launcher für Windows. Er findet die Spiele, die du schon in Steam, Epic, Ubisoft Connect, GOG, EA, Battle.net, Rockstar und im Xbox- und Microsoft-Store hast, stellt sie in einer Bibliothek zusammen und startet sie mit einem Klick. Während du spielst, zählt er deine Spielzeit und gibt dem Spiel auf Wunsch mehr Leistung.

Horizon ist mit Tauri und Rust gebaut: eine kleine native App, kein Electron-Programm. Es braucht kein Konto und sendet keine Nutzungsdaten.

## Screenshots

| Bibliothek | Statistik |
| :---: | :---: |
| ![Bibliothek mit Store-Filtern, Suche, Sortierung und Ansicht](screenshots/bibliothek.png) | ![Statistik mit Spielzeit pro Spiel und System-Anzeige](screenshots/statistik.png) |

| Einstellungen und Game Boost |
| :---: |
| ![Einstellungen: Game Boost mit drei Profilen](screenshots/einstellungen.png) |

## Funktionen

### Eine Bibliothek für jeden Store

- **Automatisch erkannt:** Steam, Epic Games, Ubisoft Connect, GOG, EA, Battle.net, Rockstar Games, Xbox und Microsoft Store, itch.io, Minecraft (Java und Bedrock) und der Prism Launcher.
- **Eigene Spiele:** Füge jede `.exe` von Hand hinzu, oder gib einen Spieleordner an, den Horizon mit durchsucht.
- **Neue Spiele erscheinen von selbst**, ohne dass du Horizon neu starten musst.
- **Suchen, sortieren, Ansicht wählen:** nach zuletzt gespielt, Spielzeit, Name oder Größe, als Raster, Liste oder kompakt. Favoriten und das Ausblenden einzelner Spiele gehören dazu.
- **Update-Hinweis:** Bei Steam-Spielen mit wartendem Update erscheint ein Badge auf dem Cover.

### Schöne Darstellung

- **Cover, Hintergrundbilder und Screenshots** kommen von IGDB, mit Steam-Grafiken als Reserve.
- **Spiel-Logos:** Bei Steam-Spielen steht das offizielle Logo statt des Titeltexts über dem Hintergrund.
- **Detailseite** mit Beschreibung, Screenshots, Entwickler, Veröffentlichung und Genre.
- **Neuigkeiten und Achievements** der Steam-Spiele, ohne API-Schlüssel.
- **Hell, Dunkel oder System,** zwei Designs (Standard und Konsole), Deutsch und Englisch.
- **Flüssige Animationen:** Fällt die Bildrate unter 24 FPS, schaltet Horizon Effekte selbst herunter.

### Game Boost

- Während ein Spiel läuft, das du über Horizon gestartet hast, bekommt es hohe Priorität.
- Drei Profile: **Ausgewogen** (nur das Spiel), **Wettbewerb** (zusätzlich werden Browser, Spotify, OneDrive und ähnliche Programme gedrosselt) und **Extrem** (zusätzlich der Energiesparplan „Höchstleistung").
- Beim Beenden des Spiels wird alles zurückgesetzt. Horizon verändert nichts dauerhaft und greift nicht in Spiele ein, ist also mit Anti-Cheat-Programmen verträglich.
- Der Boost ist standardmäßig aus.

### Statistik

- **Spielzeit** über alle Stores: heute, 7 Tage, 30 Tage und gesamt.
- **Spielzeit nach Spiel** für Tag, Woche, Monat oder insgesamt.
- **Aktivitätskalender** und Tageszeiten, dazu die zuletzt gespielten Sitzungen.
- **Systemanzeige** mit Auslastung von CPU und GPU, Arbeitsspeicher, Temperatur und Ping.
- **Speicherplatz** deiner Laufwerke in den Einstellungen.

### Freunde und Discord

- **Freunde:** Deine Steam-Freunde mit Online-Status und aktuellem Spiel, in einem Fenster oben rechts. Dafür ist kein Anmelden bei Horizon nötig.
- **Discord-Status:** Zeigt, welches Spiel du über Horizon gerade spielst.

### Alles andere

- **Controller:** Die ganze Oberfläche lässt sich mit Xbox-, PlayStation- und anderen Controllern bedienen.
- **Tray und Autostart:** Horizon kann mit Windows starten und im Hintergrund weiterlaufen.
- **Ruhiger Start:** Beim Spielstart bleibt das Fenster des Store-Launchers im Hintergrund, soweit das möglich ist.
- **Automatische Updates:** Horizon prüft beim Start auf eine neue Version und installiert sie.

## Installation

1. Lade die Datei `Horizon_x.y.z_x64-setup.exe` von der [Releases-Seite](../../releases/latest) herunter.
2. Starte den Installer.
3. Beim ersten Start sucht Horizon nach deinen Spielen.

Voraussetzungen: Windows 10 oder 11 (64 Bit) mit WebView2. WebView2 ist in Windows 11 enthalten.

### Hinweis zu Windows-Warnungen

Der Installer ist noch nicht mit einem Zertifikat signiert. Deshalb kann Windows SmartScreen beim ersten Start warnen („Der Computer wurde durch Windows geschützt"), und der Defender kann die Datei fälschlich als Bedrohung melden. Das ist bei neuen, unsignierten Programmen häufig. So gehst du vor:

- **SmartScreen:** auf „Weitere Informationen" und dann auf „Trotzdem ausführen" klicken.
- **Defender:** Meldet er `Trojan:Win32/...!ml`, ist das eine Erkennung durch maschinelles Lernen. Du kannst die Datei in der Windows-Sicherheit unter dem Schutzverlauf zulassen oder den Ordner `%LOCALAPPDATA%\Horizon` von der Prüfung ausnehmen.

Du kannst die Datei auch bei [virustotal.com](https://www.virustotal.com) prüfen lassen, bevor du sie startest.

### Cover von IGDB (optional)

Ohne weitere Einrichtung nutzt Horizon die Bilder von Steam. Für Cover und Hintergründe aus IGDB brauchst du einen kostenlosen Zugang bei Twitch:

1. Lege auf [dev.twitch.tv/console/apps](https://dev.twitch.tv/console/apps) eine Anwendung an (Redirect-URL `http://localhost`, Kategorie *Application Integration*, Typ *Vertraulich*).
2. Erstelle im Ordner `%APPDATA%\local.horizon.launcher\` eine Datei namens `.env` mit diesem Inhalt:

```
TWITCH_CLIENT_ID=deine-client-id
TWITCH_CLIENT_SECRET=dein-client-secret
```

3. Starte Horizon neu.

Optional kannst du in derselben Datei `DISCORD_CLIENT_ID=...` eintragen, damit der Discord-Status funktioniert. Die Zugangsdaten bleiben auf deinem PC und werden nur an Twitch und IGDB gesendet.

## Datenschutz

- Horizon läuft auf deinem PC. Es gibt kein Konto und keine Nutzungsstatistik.
- Es liest die Spiele-Dateien der Stores nur und ändert sie nicht. Passwörter von Stores sieht und speichert Horizon nicht.
- Zum Laden von Bildern, Beschreibungen, Neuigkeiten und dem Freundestatus fragt Horizon IGDB, Steam und GitHub (für Updates) ab.
- Deine Spielzeiten und Einstellungen liegen in einer Datei unter `%APPDATA%\local.horizon.launcher\`.

## Hinweis

Dieses Repository enthält nur die fertigen Versionen von Horizon. Der Quellcode ist nicht öffentlich.

Horizon ist ein privates Projekt und steht in keiner Verbindung zu Steam, Epic Games, Ubisoft, GOG, EA, Blizzard, Rockstar, Microsoft, Discord oder IGDB. Alle Namen und Logos gehören ihren jeweiligen Inhabern.
