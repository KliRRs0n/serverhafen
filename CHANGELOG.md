# Changelog

## 3.2.1 – 2026-12-06

### Neues Spiel
- **No One Survived** – Servername, Passwort, Spielstand und Admin-Passwort werden in die Game.ini eingetragen, Verbinden-Hinweis inklusive
### Verbessert
- Verlangt ein Server-Download doch ein Steam-Konto, versucht Serverhafen es automatisch noch einmal mit deinem Steam-Benutzernamen aus den Einstellungen

## 3.2.0 – 2026-12-06

### Neu
- **Englische Version**: App und Website gibt es jetzt komplett auf Englisch. Die App richtet sich nach der Windows-Sprache; umschalten unter Einstellungen → Sprache oder unten im Fenster
### Behoben
- Der Tab „Verbinden“ zeigte kurz den Port eines anderen Servers an

## 3.1.0 – 2026-12-06

### Neue Spiele
- **Hytale** – lädt den Server über den offiziellen Hytale Downloader (einmalige Anmeldung mit dem Hytale-Konto im Browser), startet mit Java 25
- **Medieval Engineers** – Servername, Port und Spielerzahl werden automatisch gesetzt
- **Windrose** – Servername, Passwort, Spielerzahl und auf Wunsch ein eigener Einladungscode werden gesetzt. Der Einladungscode steht direkt im Tab „Verbinden“
### Verbessert
- Für Hytale sucht Serverhafen automatisch eine passende Java-Version (25 oder neuer), auch wenn mehrere installiert sind

## 3.0.9 – 2026-12-06

### Neue Spiele
- **Assetto Corsa** – Servername, Passwort und Ports werden automatisch eingetragen, der Server erscheint in der Online-Liste (braucht dein Steam-Konto mit dem Spiel)
- **Astroneer** – Port, öffentliche IP, Servername, Passwort und Besitzer werden automatisch gesetzt
- **FiveM (GTA V)** – lädt den offiziellen FXServer inklusive txAdmin. Neuer Knopf „txAdmin öffnen“ führt direkt ins Web-Panel
### Verbessert
- Web-Panels (z. B. txAdmin) werden nie ins Internet freigegeben, nur auf deinem PC erreichbar

## 3.0.8 – 2026-12-05

### Neu
- **Spieler-Verwaltung** für Rust und Minecraft: neuer Tab „Spieler“ mit allen Spielern online – kicken, bannen (mit Grund), entbannen, Offline-Bann per SteamID/Name und Nachricht an alle
- Rust nutzt dafür RCON. Ist kein Passwort eingetragen, erzeugt Serverhafen automatisch ein sicheres RCON-Passwort
### Sicherheit
- Der RCON-Port wird nicht mehr ins Internet freigegeben – er ist nur noch auf deinem PC erreichbar
### Behoben
- Direktaufruf einer Server-Seite blieb manchmal bei „lade …“ hängen
- Nach dem Anlegen eines neuen Servers kam „Server nicht gefunden“ – jetzt geht es zurück zur Übersicht, dort siehst du den Installationsfortschritt

## 3.0.7 – 2026-12-05

### Verbessert
- **Rust:** Meldungen wie Verbinden, Spawnen, Chat und Trennen erscheinen in der Konsole nicht mehr doppelt (Rust schreibt sie über zwei Kanäle gleichzeitig)

## 3.0.6 – 2026-12-05

### Behoben
- **Internet-Freigabe:** Hat der Router mehrere Internet-Verbindungen (z. B. DSL und Kabel/IP), nimmt Serverhafen jetzt automatisch die aktive – vorher kam bei manchen Routern „Router lehnt ab (403 Not available Action)“
- Weitere Rückfall-Versuche bei der Portfreigabe (ohne Ablaufzeit, UPnP IGD 2)
### Verbessert
- Lehnt der Router trotzdem ab, erklärt Serverhafen jetzt verständlich warum und was du im Router einstellen musst

## 3.0.5 – 2026-12-05

### Neu
- **Discord in der App:** Auf der Startseite siehst du jetzt, wer gerade im Serverhafen-Discord online ist – mit Beitreten-Button
### Verbessert
- Statusfenster auf der Startseite zeigt den Namen deines PCs

## 3.0.4 – 2026-12-05

### Verbessert
- Harmlose Meldungen (z. B. Unity „Curl error 6“, Steam „Assertion Failed“) werden in der Konsole **grau** dargestellt
- Beendet sich ein Server unerwartet, zeigt die Konsole die **wahrscheinliche Ursache** an und speichert automatisch einen **Absturzbericht**
- Läuft von einem früheren Start noch ein alter Serverprozess, wird er vor dem Start beendet
### Behoben
- Valheim: Passwort wird jetzt schon beim Anlegen und Speichern geprüft (Pflicht, mind. 5 Zeichen, darf nicht im Servernamen stehen) (häufige Ursache für „Code 0“)
- Spieleliste von der Website überschreibt keine neuen Einstellungen der App mehr

## 3.0.3 – 2026-12-05

### Neu
- **Fehler melden** direkt in der App: Version, Windows-Version und auf Wunsch das Konsolen-Log des betroffenen Servers werden automatisch mitgeschickt
- Discord-Button in der App, sobald auf der Website ein Discord-Link eingetragen ist

## 3.0.2 – 2026-12-05

### Behoben
- Router-Suche (UPnP) fand die FRITZ!Box manchmal nicht – vor allem, wenn ein VPN wie Tailscale läuft. Gesucht wird jetzt über alle Netzwerkadapter, mit zwei Versuchen.
### Neu
- Klappt die Suche nicht, wird der Router direkt angefragt (Standard-Gateway)
- Der gefundene Router wird gemerkt und beim nächsten Mal sofort benutzt
- Button **Router neu suchen** im Reiter Verbinden
- Router-Adresse kann in den Einstellungen von Hand eingetragen werden
- Schlägt die Router-Freigabe fehl, wird sie nach 5 Sekunden automatisch noch einmal versucht

## 3.0.1 – 2026-12-05

### Geändert
- Neue Adresse für Updates und Spieleliste: serverhafen.christopherteuchner.de (alte Einstellung wird automatisch umgestellt)
### Behoben
- CPU- und RAM-Balken auf der Übersicht wurden falsch dargestellt

## 3.0.0 – 2026-12-05

### Neu
- **Spieleliste kommt von der Website** – neue Spiele ohne App-Update
- **Eingebauter Updater**: Hinweis „Version X ist da“, Installation mit einem Klick, Server werden vorher sauber gestoppt
- **Spiel wünschen** direkt in der App
- **Unterstützen**-Button und Ankündigungen von der Website
- Verbindungstipps je Spiel, z. B. Rust: client.connect …
- Hinweis „Vom eigenen PC mit 127.0.0.1 verbinden“
- Einstellungen: Update-Server und „Jetzt nach Updates suchen“
### Sicherheit
- Updates werden per SHA-512-Prüfsumme kontrolliert
- Einträge der Online-Spieleliste werden geprüft, bevor sie benutzt werden

## 2.0.0 – 2026-12-05

### Neu
- **Eigene Windows-App** mit Installer – keine Admin-Rechte nötig, Verknüpfung auf Desktop und im Startmenü
- Läuft im Tray weiter, wenn das Fenster geschlossen wird und Server laufen
- **Internet-Freigabe per Schalter**: Ports werden automatisch im Router freigegeben (UPnP) und in der Windows-Firewall geöffnet – beim Stoppen wieder geschlossen
- Erkennung von DS-Lite/CGNAT mit Hinweis
- **49 Spiele** (28 neue), u. a. ARK: Survival Ascended, Eco, Icarus, Return to Moria, Space Engineers, Arma Reforger, Squad, Insurgency: Sandstorm, Euro Truck Simulator 2, American Truck Simulator, Terraria, Avorion, Barotrauma, Empyrion, Stationeers, The Forest, Astroneer, Killing Floor 2, Mordhau, Pavlov VR, Wreckfest, Hurtworld, Starbound und mehrere Source-Spiele
- Titelbilder für alle Spiele
- Speicherort für Server und Backups frei wählbar
### Geändert
- Einstellungen und Daten liegen jetzt unter %LOCALAPPDATA%\Serverhafen
- Firewall-Freigabe fragt per Windows-Abfrage nach Admin-Rechten – Serverhafen selbst läuft ohne

## 1.0.0 – 2026-12-05

### Die erste Version
- 21 Spiele: Valheim, Palworld, Enshrouded, 7 Days to Die, Project Zomboid, V Rising, Satisfactory, Rust, ARK, Conan Exiles, Core Keeper, Sons of the Forest, Abiotic Factor, Unturned, CS2, Garry's Mod, TF2, Left 4 Dead 2, DayZ, Arma 3, Minecraft Java
- SteamCMD wird beim ersten Server automatisch von Valve geladen
- Server installieren, starten, stoppen, neu starten, hart beenden
- **Update** und **Prüfen & reparieren** per Klick
- Live-Konsole mit Befehlseingabe (auch für SteamCMD-Login und Steam Guard)
- CPU- und RAM-Anzeige pro Server, Laufzeit
- Portprüfung vor dem Start
- Automatischer Neustart nach Absturz (max. 3× in 10 Minuten), Autostart, täglicher Neustart
- Backups der Spielstände: automatisch und manuell, wiederherstellen, herunterladen
- Datei-Explorer mit Editor für Config-Dateien
- Verbindungsinfos mit öffentlicher und lokaler IP, Windows-Firewall-Freigabe
- Optionales Admin-Passwort, Zugriff aus dem Heimnetz zuschaltbar
- Läuft im Browser (Node.js + Start.bat)
