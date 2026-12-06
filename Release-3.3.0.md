## Neu in 3.3.0: Serverhafen für Linux 🐧

- **Linux-Version**: als **AppImage** (läuft auf fast jeder Distribution) und als **.deb** für Ubuntu, Debian und Mint
- **38 der 55 Spiele** laufen unter Linux mit dem nativen Linux-Server. Spiele ohne Linux-Server sind im Katalog ausgegraut.
- **FiveM, DayZ und Killing Floor 2** laufen jetzt auch unter Linux
- Linux: Steam-Bibliotheken und Bibliothekspfade werden automatisch eingerichtet, klare Hinweise bei fehlenden Paketen, Firewall-Befehle (ufw) zum Kopieren

### Download
| System | Datei |
|---|---|
| Windows 10/11 | `Serverhafen-Setup-3.3.0.exe` |
| Ubuntu / Debian / Mint | `serverhafen_3.3.0_amd64.deb` → `sudo apt install ./serverhafen_3.3.0_amd64.deb` |
| Andere Linux-Distributionen | `Serverhafen-3.3.0-x86_64.AppImage` → `chmod +x` und starten |

**Windows:** SmartScreen-Warnung? „Weitere Informationen“ → „Trotzdem ausführen“. Bestehende Installationen melden das Update in der App.

**Linux:** SteamCMD braucht 32-Bit-Bibliotheken: `sudo apt install lib32gcc-s1` (Debian/Ubuntu) bzw. `sudo dnf install glibc.i686 libstdc++.i686` (Fedora).

---

**English:** Serverhafen now runs on Linux – as an AppImage and a .deb package. 38 of the 55 games run with their native Linux server; FiveM, DayZ and Killing Floor 2 now work on Linux too. On Linux, SteamCMD needs 32-bit libraries (`sudo apt install lib32gcc-s1`).
