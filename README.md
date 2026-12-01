
# SecureVault

**SecureVault** ist ein Passwortmanager für **Android** und **Windows** (zusätzlich als experimentelle Version für **Linux**). Er speichert deine Zugangsdaten verschlüsselt in einem Tresor, füllt sie in Apps und Browsern automatisch aus und hilft dir, schwache, doppelt verwendete und geleakte Passwörter zu finden.

Entwickelt mit **.NET MAUI 10** (C#) als Einzelprojekt von [AerosElectron](https://github.com/AerosElectron).

## Funktionen

### Tresor
- Passwörter, Benutzernamen, E-Mail-Adressen, Websites und Notizen übersichtlich verwalten
- Suchen, Filtern, Sortieren und Mehrfachauswahl in der Passwortliste
- Website-Symbole für schnelle Orientierung
- Eingebauter **Passwortgenerator**
- **Einmalcodes (TOTP)** direkt im Eintrag, ohne zusätzliche Authenticator-App
- **Passkeys** speichern und verwenden (Android)

### Sicherheit
- Der Tresor ist mit **AES-256-GCM** verschlüsselt. Der Schlüssel wird mit **PBKDF2** (SHA-256, 100.000 Runden) aus deinem Tresor-Passwort abgeleitet.
- **Zwei-Faktor-Anmeldung (MFA)** und optional **Biometrie** (Fingerabdruck, Gesicht)
- **Automatische Sperre** nach einer einstellbaren Zeit ohne Eingabe (30 Sekunden bis 30 Minuten)
- **Wiederherstellungsschlüssel**, falls du das Tresor-Passwort vergisst
- **Sicherheitscheck:** erkennt schwache und mehrfach verwendete Passwörter und prüft über die Dienst-Schnittstelle von *Have I Been Pwned*, ob ein Passwort in bekannten Datenlecks vorkommt. Dabei verlässt dein Passwort das Gerät nie, übertragen wird nur ein Teil seines Hashes (k-Anonymität).
- Schutz vor Screenshots und Bildschirmaufnahmen (in den Einstellungen schaltbar)

### Komfort
- **Autofill** für Apps und Browser unter Android, inklusive Speichern und Aktualisieren neuer Zugangsdaten
- **Import** aus Google (Chrome), KeePass, Proton Pass, Bitwarden und Microsoft Authenticator; **Export** als KeePass-CSV
- **Abgleich zwischen Geräten** über deinen eigenen Google-Drive-App-Ordner (verschlüsselte Tresordatei)
- **Automatische Backups** im einstellbaren Zeitabstand, auf dem Gerät und optional in Google Drive
- **Handy-Freigabe:** neue Geräte per QR-Code vom Smartphone bestätigen
- **Benachrichtigungen** über die verbleibende Sperrzeit und neue Updates
- **Automatische Updates:** prüft auf neue Versionen in den GitHub-Releases und lädt sie auf Wunsch herunter

## Unterstützte Plattformen

| Plattform | Mindestversion |
|-----------|----------------|
| Android   | 7.0 (API 24)   |
| Windows   | Windows 10 (Version 1809) oder neuer, Windows 11 empfohlen |
| Linux     | Arch Linux und Debian (experimentell, siehe [Linux](#linux-experimentell)) |

## Installation

1. Öffne den Bereich [**Releases**](https://github.com/AerosElectron/SecureVault/releases) dieses Repositories.
2. Lade die aktuelle Version herunter:
   - **Android:** die `.apk`-Datei. Erlaube bei Nachfrage die Installation aus dieser Quelle.
   - **Windows:** das Setup (`.exe`).
   - **Linux:** derzeit noch kein fertiges Paket, siehe [Linux](#linux-experimentell).
3. Starte SecureVault und lege dein Tresor-Passwort sowie die Zwei-Faktor-Anmeldung fest.
4. **Notiere dir den Wiederherstellungsschlüssel** und bewahre ihn getrennt vom Gerät auf.

## Linux (experimentell)

SecureVault läuft als erster Messlauf auch unter **Arch Linux** und **Debian**. Die Oberfläche ist dieselbe wie unter Android und Windows. Weil .NET MAUI selbst Linux nicht unterstützt, wird sie über [OpenMaui](https://github.com/open-maui/maui-linux) (MIT-Lizenz, SkiaSharp) unter X11 und Wayland gezeichnet. Geheimnisse, die SecureVault im sicheren Speicher des Geräts ablegt, liegen unter Linux im Schlüsselbund des Systems (Secret Service, z. B. GNOME Keyring, KWallet oder KeePassXC).

Voraussetzungen:
- **.NET 10 SDK**
- **libsecret** mit dem Programm `secret-tool` sowie ein laufender, entsperrter Schlüsselbund
- X11- bzw. Wayland-Sitzung mit Grafiktreiber (Mesa), Fontconfig und den X11-Bibliotheken

### Arch Linux

```bash
sudo pacman -S --needed dotnet-sdk-10.0 libsecret fontconfig libx11 libxrandr libxcursor libxi mesa
cd <Projektordner>/Linux
dotnet build -c Release 2>&1 | tee build.log
dotnet run -c Release -- --selbsttest
dotnet run -c Release
```

`<Projektordner>` ist der Ordner mit dem SecureVault-Quelltext. Der Befehl mit `--selbsttest` prüft ohne Fenster die Plattformdienste (Einstellungen, Schlüsselbund, Zwischenablage, Browser, Netzwerk). Danach startet der letzte Befehl die App.

### Debian

Das .NET-10-SDK kommt von [Microsoft](https://dotnet.microsoft.com/download). Die übrigen Pakete:

```bash
sudo apt install libsecret-tools libfontconfig1 libx11-6 libxrandr2 libxcursor1 libxi6 libgl1
```

Danach bauen und starten wie unter Arch Linux (ab `cd <Projektordner>/Linux`).

### Browser-Erweiterung (Autofill)

Unter Linux gibt es keinen systemweiten Autofill, den Browser nutzen. Stattdessen füllt SecureVault über eine Browser-Erweiterung aus (Chrome, Chromium, Edge, Brave, Vivaldi und Firefox): Unter dem Anmelde- oder Passwortfeld erscheinen die passenden Einträge, ein Klick füllt Benutzername und Passwort ein. Nach dem Anmelden fragt die Erweiterung außerdem, ob neue oder geänderte Passwörter gespeichert werden sollen.

1. SecureVault einmal starten (die App trägt sich bei den Browsern ein) oder im Terminal `securevault --browser-setup` ausführen. Die Ausgabe nennt den Ordner der Erweiterung. Danach den Browser einmal neu starten.
2. Erweiterung im Browser laden:
   - **Chrome, Chromium, Edge, Brave, Vivaldi:** `chrome://extensions` (bei Edge `edge://extensions`, bei Brave `brave://extensions`) öffnen, den Entwicklermodus einschalten, „Entpackte Erweiterung laden“ wählen und den Ordner `~/.local/share/SecureVault/BrowserExtension/Chromium` auswählen.
   - **Firefox:** `about:debugging#/runtime/this-firefox` öffnen, „Temporäres Add-on laden“ wählen und die Datei `~/.local/share/SecureVault/BrowserExtension/Firefox/manifest.json` auswählen. Firefox vergisst temporäre Add-ons beim Beenden.
3. SecureVault entsperren, auf das SecureVault-Symbol der Erweiterung klicken und „Mit SecureVault koppeln“ wählen. In der App bestätigen. Die Kopplung ist nötig, damit nur diese Erweiterung Zugangsdaten abrufen darf.

Grenzen: Browser, die als Flatpak oder Snap laufen, dürfen das Verbindungsprogramm meist nicht starten. Die App muss laufen und entsperrt sein. Mit `securevault --browser-remove` trägt sich SecureVault bei den Browsern wieder aus. Bei Problemen zeigt `securevault --selbsttest` die Zeile „Browser-Anbindung“.

### Hinweise

- Unter Linux gibt es keine Biometrie und noch keine Passkeys. Die Anmeldung läuft über das Tresor-Passwort. Zugangsdaten füllt SecureVault in Browsern über die Browser-Erweiterung aus (siehe unten).
- Nicht alle Funktionen sind unter Linux getestet. 

