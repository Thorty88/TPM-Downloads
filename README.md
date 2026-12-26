# Th0rtys Printer Monitor

**Zwei Bambu-Lab-Drucker gleichzeitig im Blick** · Windows x64 · Deutsch / English

[**TPM 0.1.3 herunterladen**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.3/TPM-0.1.3-Setup-x64.exe) · [Versionshinweise](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.1.3) · [English](#english) · [Ko-fi](https://ko-fi.com/tflfilamentlager)

TPM zeigt dir direkt im lokalen Netzwerk, welcher Druck zuerst fertig wird, welches Filament gerade läuft und welche Düse vorheizt. Du kannst einen Drucker auf den zweiten Monitor ziehen und sein Fenster im Vordergrund halten.

![TPM mit sieben Hotends am P3C links und zwei AMS am H2S rechts](images/compact013.png)

*TPM 0.1.3 mit Beispieldaten. Die Raster ersetzen private Kamerabilder. Links ist Düse 4 aktiv, rechts läuft Filament aus B2. Das orange Heizsymbol zeigt die Trocknung in AMS A.*

### Beim Drucken

- **Bild vergrößern** · Ziehe den Griff unter der Kamera nach unten. Ein Doppelklick auf den Griff setzt nur diese Aufteilung zurück. Ein Doppelklick ins Bild öffnet das Vollbild.
- **Filament verfolgen** · Farbe, Material und Restmenge bleiben zusammen sichtbar. Ein Fragezeichen bedeutet unbekannter Füllstand. Beim P3C siehst du Ist- und Solltemperatur jeder Düse.
- **Aufnahme kopieren** · Das Kamerasymbol kopiert ein Bild mit oder ohne Statusdaten in die Zwischenablage. Die Glühbirne schaltet das Licht. Das ist der einzige Schaltbefehl an den Drucker.

### Nach dem Druck

![Abgeschlossener Druck mit geschätzter Abweichung](images/late-end.png)

Der Slicer hat 1 h 05 min berechnet. Der Druck dauerte geschätzt 1 h 07 min. Das **≈** kennzeichnet die Schätzung, wenn TPM später gestartet wurde. Bei fehlender Grundlage erscheint ein Strich.

![Kamera im Standby mit Wiedergabetaste](images/standby013.png)

Sind nach Druckende alle Düsen unter 50 °C oder ist das Licht aus, pausiert das Video. Die Druckerdaten bleiben sichtbar. Mit der Wiedergabetaste kannst du sofort wieder nachsehen.

### Installation und erster Start

1. Lade nur die oben verlinkte **Setup-EXE** herunter. .NET und FFmpeg sind enthalten. Wähle bei Bedarf deinen Installationsordner. Windows kann wegen des selbst ausgestellten Testzertifikats warnen. Du musst kein Zertifikat installieren.
2. Öffne **Einstellungen → Drucker hinzufügen**. Wähle einen gefundenen Drucker oder trage die Daten manuell ein. Halte den LAN-Zugangscode bereit und vergib einen eigenen Namen.
3. Fehlt das Livebild, stoppe die Kameraansicht für diesen Drucker in Bambu Studio und prüfe die LAN-Liveansicht am Gerät. **F1** öffnet die Anleitung.

#### IP-Adresse, Zugangscode und Livebild finden

Öffne am P3C oder H2S über das Zahnrad die Einstellungen und wähle „Nur LAN“. Die Menübezeichnung kann je nach Firmware abweichen. Lies die Werte auf deinem eigenen Display ab. Die Grafik zeigt erfundene Beispiele.

![P3C und H2S mit Markierungen für IP, Zugangscode und LAN-Liveansicht](images/lan-display.png)

① IP-Adresse und ② Zugangscode gehören in die gleichnamigen Felder in TPM. Verwende den Zugangscode des Druckers. Dein WLAN-Passwort brauchst du dafür nicht.

③ Schalte „Liveansicht im LAN-Modus“ ein, wenn du das Kamerabild direkt in TPM sehen möchtest. Damit gibt der Drucker das Video im Heimnetz frei. Für Druckstatus, Temperaturen und Fortschritt kann dieser Schalter aus bleiben.

Lass den oberen Schalter „Nur LAN“ unverändert. Für das Livebild muss er nicht eingeschaltet sein. Wenn du ihn aktivierst, trennt der Drucker die Verbindung zu Bambu Cloud und Bambu Handy.

**Update von 0.1.2** · Einstellungen → Nach Updates suchen. Bei 0.1.1 zuerst die alte Version deinstallieren und die Drucker neu einrichten.

**Kompatibilität** · LAN-Bild und Status wurden mit P3C und H2S erprobt. Bei weiteren Profilen hängen die verfügbaren Daten von Modell und Firmware ab.

---

[Fehler melden](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Verbesserung vorschlagen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

### Dein Drucker fehlt? Hilf beim Testen!

Einige Druckermodelle fehlen noch oder werden nur teilweise unterstützt. Wenn du dein Modell mit TPM testen möchtest, [melde dich über GitHub Issues](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml). Schreib kurz, welchen Drucker du hast, welches AMS du gegebenenfalls nutzt und was du ausprobieren möchtest. Wenn du TPM schon getestet hast, hilft auch ein Hinweis, was funktioniert und was fehlt.

Issues sind öffentlich. Bitte entferne Zugangscodes, Seriennummern und IP-Adressen auch aus Screenshots.

## English

[**Download TPM 0.1.3 for Windows x64**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.3/TPM-0.1.3-Setup-x64.exe) · [Release notes](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.1.3)

Monitor two Bambu Lab printers over your local network. The screenshots above show sample data and test patterns in place of private camera feeds. The P3C has nozzle 4 in use. The H2S feeds from B2 while AMS A is drying filament.

- **Video** · Drag the divider to resize each feed or double-click it to reset. Double-click the video for full screen. Detach a printer and pin it on a second monitor. Copy screenshots with or without status information.
- **Materials** · Check spool colours, remaining filament and nozzle temperatures. A question mark means the fill level is unknown. The light is the only printer control.
- **Timing** · Compare elapsed time with the slicer estimate. If TPM joins mid-print, ≈ marks estimated values. A dash means insufficient data.
- **Standby** · After printing, video pauses when all nozzles are below 50 °C or the light is off. Status updates continue. Press Play to resume.

### Getting started

1. Download the single offline installer with .NET and FFmpeg included. Windows may warn about the self-signed test certificate. No certificate installation is required.
2. Open **Settings → Add printer**. Select a discovered printer or enter its details manually. Provide the LAN access code and choose a name.
3. If video is unavailable, stop live view for that printer in Bambu Studio and check LAN live view on the printer. Press **F1** for the guide.

#### Find the IP address, access code and live view setting

On the P3C or H2S, tap the gear to open Settings and select “LAN Only”. Menu names can vary by firmware. Use the values from your own display. The German illustration shows fictional examples.

![P3C and H2S display with IP address, access code and LAN live view marked](images/lan-display.png)

Enter ① IP address and ② access code (“Zugangscode”) in the matching fields in TPM. Use the code shown on the printer. Your Wi-Fi password is not required.

③ Enable LAN live view (“Liveansicht im LAN-Modus”) for direct video in TPM. This makes the camera stream available on your local network. You can leave it off for print status, temperatures and progress alone.

Leave the top “LAN Only” switch (“Nur LAN”) unchanged. Live video works with it off. Enabling it disconnects the printer from Bambu Cloud and Bambu Handy.

From 0.1.2 use **Settings → Check for updates**. From 0.1.1 uninstall the previous version and set up printers again. LAN video and status were tested on P3C and H2S. Other profiles depend on the model and firmware.

[Report a bug](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Suggest an improvement](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

### Missing your printer? Help test TPM!

Some printer models are missing or only partially supported. If you’re willing to test yours, [get in touch through GitHub Issues](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml). Tell us your printer model, which AMS you use if any, and what you’d like to try. If you’ve already tested TPM, let us know what works and what’s missing.

Issues are public. Please remove access codes, serial numbers and IP addresses from your message and screenshots.

[FFmpeg 8.1.2 · Quellcode / Source · LGPL 2.1+](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.1/FFmpeg-8.1.2-source.tar.gz) · [Support TPM on Ko-fi](https://ko-fi.com/tflfilamentlager)
