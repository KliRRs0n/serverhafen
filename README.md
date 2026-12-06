<p align="center"><img src="docs/logo.png" alt="Serverhafen" width="420"></p>

<p align="center"><b>Kostenloser Game-Server-Manager für Windows – aus Leidenschaft, ohne Abo.</b><br>
<a href="https://serverhafen.christopherteuchner.de">Website</a> · <a href="https://serverhafen.christopherteuchner.de/changelog.php">Changelog</a> · <a href="#english">English</a></p>

---

Serverhafen installiert Dedicated Server für **55 Spiele** per Klick, startet sie, sichert die Spielstände und gibt sie auf Wunsch fürs Internet frei. Alles läuft lokal auf deinem PC, ohne Konto und ohne Abo.

![Übersicht](docs/screenshots/01-app-uebersicht.png)

## Funktionen
- **55 Spiele**: u. a. Valheim, Palworld, Enshrouded, Rust, ARK, DayZ, Minecraft, Satisfactory, V Rising, Hytale, FiveM, ETS2, Project Zomboid, Sons of the Forest
- Download per **SteamCMD** (wird automatisch geladen), Minecraft direkt von Mojang, FiveM und Hytale über die offiziellen Downloads
- Starten, Stoppen, Neustart, Update, „Prüfen & reparieren“
- **Live-Konsole** mit Befehlseingabe, harmlose Meldungen werden ausgegraut, Crash-Logs werden gespeichert
- **Internet-Freigabe per Schalter**: Ports per UPnP im Router + Windows-Firewall, beim Stoppen wieder zu
- **Admin-Panel** für Rust (WebRCON) und Minecraft: Spieler kicken, bannen, entbannen
- Backups (automatisch & manuell), Datei-Explorer mit Editor, Auto-Neustart nach Absturz
- Eingebauter Updater mit Prüfsumme, Deutsch & Englisch

| Spielekatalog | Live-Konsole | Internet-Freigabe |
|---|---|---|
| ![](docs/screenshots/02-app-spielekatalog.png) | ![](docs/screenshots/04-app-live-konsole.png) | ![](docs/screenshots/05-app-internet-freigabe.png) |

## Installieren
Installer von der [Website](https://serverhafen.christopherteuchner.de) oder unter [Releases](../../releases) laden und ausführen. Admin-Rechte sind nicht nötig.

> **SmartScreen-Warnung?** Der Installer ist (noch) nicht signiert. „Weitere Informationen“ → „Trotzdem ausführen“.

## Aufbau des Repos
| Ordner | Inhalt |
|---|---|
| `app/` | Die Anwendung: Node.js-Server (`server.js`, ohne Abhängigkeiten), Weboberfläche (`public/`), Electron-Hülle (`electron/`), Installer (`build/`) |
| `website/` | Die Website (PHP 7.4+, ohne Datenbank): Download, Spieleliste, Wunschliste, Fehlermeldungen, Admin-Bereich, Update-API |
| `docs/` | Screenshots & Logo |

## Selbst starten / bauen
**Ohne Installation (Browser):** [Node.js](https://nodejs.org) ab 22 installieren, in `app/` `Start.bat` ausführen → http://127.0.0.1:8420

**Desktop-App bauen:**
```bash
cd app
npm install
npx electron-builder --win --x64 --dir   # → dist/win-unpacked
cd build && makensis installer.nsi       # → dist/Serverhafen-Setup-x.y.z.exe
```
Version in `app/package.json` und `app/build/installer.nsi` (`!define VERSION`) anpassen. Bei einem Git-Tag `v*` baut GitHub Actions den Installer automatisch und hängt ihn ans Release.

## Website einrichten
Inhalt von `website/` auf einen PHP-Webspace laden, `admin.php` aufrufen und ein Admin-Passwort festlegen. Einstellungen (PayPal, Discord-Webhooks, Hinweise) landen in `website/data/settings.json`, die per `.htaccess` geschützt und nicht im Repo ist.

## Neues Spiel hinzufügen
Spiele stehen in `app/games-default.json` (und `website/data/games.json` für den Live-Katalog). Ein Eintrag braucht mindestens `id`, `name`, `appId` (Steam-Server-App), `exe`, `args` und `ports`. Wünsche gern als [Issue](../../issues/new/choose).

## Mitmachen
Fehler und Spielwünsche bitte als Issue melden. Pull Requests sind willkommen, siehe [CONTRIBUTING.md](CONTRIBUTING.md).

## Lizenz
[MIT](LICENSE) © Christopher Teuchner. Spielnamen und -bilder gehören ihren jeweiligen Rechteinhabern. Serverhafen ist ein Hobbyprojekt und steht in keiner Verbindung zu Valve oder den Spieleherstellern.

---

<a id="english"></a>
## English

Serverhafen is a free game server manager for Windows. It installs dedicated servers for **55 games** with one click, starts them, backs up saves and can open them to the internet (UPnP + Windows Firewall). Everything runs locally, no account, no subscription.

- **Install:** download the installer from the [website](https://serverhafen.christopherteuchner.de) or [Releases](../../releases). No admin rights needed. If SmartScreen warns: "More info" → "Run anyway" (not signed yet).
- **Run from source:** install Node.js 22+, run `app/Start.bat`, open http://127.0.0.1:8420
- **Build:** `cd app && npm install && npx electron-builder --win --x64 --dir`, then `makensis build/installer.nsi`
- **Website:** upload `website/` to any PHP 7.4+ host and open `admin.php`.
- The app and website are available in German and English.

Bug reports and game requests: please open an [issue](../../issues/new/choose). Licensed under [MIT](LICENSE).
