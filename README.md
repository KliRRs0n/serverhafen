<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-hell.png">
    <img src="docs/logo.png" alt="Serverhafen" width="420">
  </picture>
</p>

<p align="center"><b>Kostenloser Game-Server-Manager für Windows & Linux – aus Leidenschaft, ohne Abo.</b><br>
<a href="../../releases/latest">⬇ Download</a> · <a href="https://serverhafen.christopherteuchner.de">Website</a> · <a href="https://serverhafen.christopherteuchner.de/changelog.php">Changelog</a> · <a href="https://discord.gg/RsMVS4utE">Discord</a> · <a href="https://steamcommunity.com/groups/serverhafen">Steam-Gruppe</a> · <a href="#english">English</a></p>

<p align="center"><a href="https://discord.gg/RsMVS4utE"><img src="https://img.shields.io/badge/Discord-beitreten-5865F2?logo=discord&logoColor=white" alt="Discord beitreten"></a></p>

---

Serverhafen installiert Dedicated Server für **55 Spiele** per Klick, startet sie, sichert die Spielstände und gibt sie auf Wunsch fürs Internet frei. Alles läuft lokal auf deinem PC, ohne Konto und ohne Abo.

![Übersicht](docs/screenshots/01-app-uebersicht.png)

## Funktionen
- **55 Spiele**: u. a. Valheim, Palworld, Enshrouded, Rust, ARK, DayZ, Minecraft, Satisfactory, V Rising, Hytale, FiveM, ETS2, Project Zomboid, Sons of the Forest
- **Windows & Linux**: Installer für Windows, AppImage und .deb für Linux (38 Spiele mit nativem Linux-Server)
- Download per **SteamCMD** (wird automatisch geladen), Minecraft direkt von Mojang, FiveM und Hytale über die offiziellen Downloads
- Starten, Stoppen, Neustart, Update, „Prüfen & reparieren“
- **Live-Konsole** mit Befehlseingabe, Crash-Logs werden gespeichert
- **Internet-Freigabe per Schalter**: Ports per UPnP im Router + Firewall, beim Stoppen wieder zu
- **Admins eintragen per Klick**: SteamID oder Steam-Profil-Link einfügen – für Rust, Valheim, Minecraft, ARK, V Rising und Sons of the Forest
- **Spieler-Verwaltung** für Rust und Minecraft: kicken, bannen, entbannen, Nachrichten an alle
- **Mods für Rust mit Oxide (uMod)**: Oxide per Klick installieren, Plugins von umod.org direkt suchen und hinzufügen
- Backups (automatisch & manuell), Datei-Explorer mit Editor, Auto-Neustart nach Absturz
- Eingebauter Updater, Deutsch & Englisch

👉 **[Live-Demo ausprobieren](https://serverhafen.christopherteuchner.de/demo/)** – ohne Installation, mit Beispieldaten

| Spielekatalog | Live-Konsole | Internet-Freigabe |
|---|---|---|
| ![](docs/screenshots/02-app-spielekatalog.png) | ![](docs/screenshots/04-app-live-konsole.png) | ![](docs/screenshots/05-app-internet-freigabe.png) |

## Installieren

### Windows
1. Unter [**Releases**](../../releases/latest) die Datei `Serverhafen-Setup-x.y.z.exe` laden
2. Ausführen, Admin-Rechte sind nicht nötig
3. **SmartScreen-Warnung?** Der Installer ist (noch) nicht signiert: „Weitere Informationen“ → „Trotzdem ausführen“

### Linux
**Ubuntu / Debian / Mint (.deb):**
```bash
sudo apt install ./serverhafen_x.y.z_amd64.deb
```
**Alle anderen Distributionen (AppImage):**
```bash
chmod +x Serverhafen-x.y.z-x86_64.AppImage
./Serverhafen-x.y.z-x86_64.AppImage
```
SteamCMD braucht unter Linux 32-Bit-Bibliotheken: `sudo apt install lib32gcc-s1` (Debian/Ubuntu) bzw. `sudo dnf install glibc.i686 libstdc++.i686` (Fedora). Für Backups außerdem `zip` und `unzip`.

38 der 55 Spiele haben einen Linux-Server. Spiele, die es nur für Windows gibt (z. B. Enshrouded, V Rising, ARK: Survival Ascended), sind unter Linux ausgegraut.

Updates meldet Serverhafen selbst in der App.

## Fehler & Wünsche
Fehler melden oder Spiele wünschen geht direkt in der App, auf der [Website](https://serverhafen.christopherteuchner.de) oder hier als [Issue](../../issues).

## Community
Hilfe beim Einrichten, Spielwünsche, Neuigkeiten und Leute zum Zocken gibt es auf dem **[Serverhafen-Discord](https://discord.gg/RsMVS4utE)** und in der **[Steam-Gruppe](https://steamcommunity.com/groups/serverhafen)**.

## Hinweis
Serverhafen ist kostenlos und ein Hobbyprojekt. Spielnamen und -bilder gehören ihren jeweiligen Rechteinhabern. Serverhafen steht in keiner Verbindung zu Valve oder den Spieleherstellern.

---

<a id="english"></a>
## English

Serverhafen is a free game server manager for Windows and Linux. It installs dedicated servers for **55 games** with one click, starts them, backs up saves and can open them to the internet (UPnP + firewall). Everything runs locally, no account, no subscription.

- Add admins by pasting a SteamID or Steam profile link (Rust, Valheim, Minecraft, ARK, V Rising, Sons of the Forest)
- Player management for Rust and Minecraft (kick, ban, unban)
- Rust mods with Oxide (uMod): one-click install, search and add plugins from umod.org
- [Try the live demo](https://serverhafen.christopherteuchner.de/demo/) – no install needed

- **Windows:** download `Serverhafen-Setup-x.y.z.exe` from [Releases](../../releases/latest) and run it. No admin rights needed.
- **SmartScreen warning?** The installer isn't signed yet: "More info" → "Run anyway".
- **Linux:** `sudo apt install ./serverhafen_x.y.z_amd64.deb` or run the AppImage (`chmod +x` first). SteamCMD needs 32-bit libs (`sudo apt install lib32gcc-s1`). 38 of 55 games have a Linux server.
- The app is available in German and English and updates itself.

Bug reports and game requests: in the app, on the [website](https://serverhafen.christopherteuchner.de) or as an [issue](../../issues).

Community: join the [Serverhafen Discord](https://discord.gg/RsMVS4utE) or the [Steam group](https://steamcommunity.com/groups/serverhafen).
