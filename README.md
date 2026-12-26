# Th0rtys Printer Monitor

**TPM 0.1.4 · Windows x64** · [English](#english) · [Ko-fi](https://ko-fi.com/tflfilamentlager)

[**Setup herunterladen**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.4/TPM-0.1.4-Setup-x64.exe) · [Anleitung](https://github.com/Thorty88/TPM-Downloads/wiki/Anleitung) · [Versionshinweise](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.1.4)

Mit TPM siehst du zwei Bambu-Lab-Drucker gleichzeitig. Über den Kamerabildern stehen Auftrag, Arbeitsschritt und Fortschritt. Darunter vergleichst du Schicht, Laufzeit, Restzeit und Filamentmenge. Du kannst einen Drucker auf einen zweiten Monitor ziehen.

![TPM mit P3C und H2S, Beispieldaten](images/DE-main014.png)

*Beispieldaten mit Testbildern. Links siehst du sieben Hotends, rechts beide AMS 2 Pro.*

### Installation und erster Start

1. Lade die einzelne Setup-EXE für Windows x64 herunter. Die .NET-Laufzeit ist enthalten. Windows kann wegen des selbst ausgestellten Testzertifikats warnen. Bereits installiert? Nutze „Nach Updates suchen“ in TPM.
2. Öffne am Drucker **Einstellungen → Netzwerk → Nur LAN**. Lies IP und Zugangscode ab. „Nur LAN“ kann ausgeschaltet bleiben. Für das Kamerabild aktiviere auf unterstützten Geräten „Liveansicht im LAN-Modus“.
3. Wähle **Drucker hinzufügen** und prüfe das gefundene Gerät. Die [bebilderte Einrichtung](https://github.com/Thorty88/TPM-Downloads/wiki/DE-03) erklärt auch die manuelle Eingabe. F1 öffnet die Programmhilfe.

![Beispiel für IP, Zugangscode und LAN-Liveansicht](images/lan-display.png)

### Kamera und Druckdaten

Zoome am Mauszeiger bis 5× und verschiebe den Ausschnitt mit gedrückter mittlerer Maustaste. Ein Klick auf den Zoomfaktor setzt das Bild zurück. Beim Minimieren pausiert das Video. [Kein Livebild?](https://github.com/Thorty88/TPM-Downloads/wiki/DE-12)

![Vollbild mit Zoom und Statusdaten](images/DE-zoom014.png)

Die hervorgehobene Nummer hinter „Düse“ zeigt beim P3C das aufgenommene Hotend. Das Symbol **≈** kennzeichnet geschätzte Zeiten. Unter dem eingekreisten **i** findest du die letzte Statusmeldung und, sofern verfügbar, die Betriebsstunden.

### Dein Drucker fehlt?

P3C und H2S wurden mit echten Geräten geprüft. Weitere Modelle können fehlen oder nur teilweise funktionieren. [Beim Testen helfen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml) · [Fehler melden](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Idee einreichen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

Issues sind öffentlich. Entferne Zugangscodes, IP-Adressen und Seriennummern auch aus Bildern.

## English

[**Download TPM 0.1.4 for Windows x64**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.4/TPM-0.1.4-Setup-x64.exe) · [Guide](https://github.com/Thorty88/TPM-Downloads/wiki/Guide) · [Release notes](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.1.4)

Monitor two Bambu Lab printers side by side. See the job, current step and progress above each video. Compare layers, elapsed time, remaining time and filament usage below. Detach a printer to move it to another monitor.

![TPM with sample data and test images for P3C and H2S](images/EN-main014.png)

### Getting started

1. Download the single setup EXE with the .NET runtime included. Windows may warn about the self-signed test certificate. If TPM is already installed, use Check for updates.
2. On the printer, go to **Settings → Network → LAN Only**. Read the IP address and access code. LAN Only can stay off. Enable live view in LAN mode for video on supported printers.
3. Select **Add printer** and verify the detected device. The [illustrated setup guide](https://github.com/Thorty88/TPM-Downloads/wiki/EN-03) also covers manual entry. Press F1 for help.

![Example IP address, access code and LAN live view](images/lan-display.png)

### Video and print data

Zoom up to 5× at the pointer. Hold the middle mouse button to pan. Click the zoom indicator to reset. Video pauses when minimized. [No live video?](https://github.com/Thorty88/TPM-Downloads/wiki/EN-12)

![Fullscreen video controls and zoom indicator](images/EN-zoom014.png)

The highlighted number next to Nozzle identifies the active P3C hotend. **≈** marks estimated times. Click the circled **i** for the last status report and operating hours when available.

### Missing your printer?

P3C and H2S were tested on real hardware. Other models may be missing or partially supported. [Help test a printer](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml) · [Report a bug](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Suggest an improvement](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

Issues are public. Remove access codes, IP addresses and serial numbers from text and screenshots.

---

TPM 0.1.4 · Avalonia · Windows Media Foundation · [Ko-fi](https://ko-fi.com/tflfilamentlager)

[FFmpeg 8.1.2 · Quellcode für ältere Versionen / Source for older releases](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.1/FFmpeg-8.1.2-source.tar.gz)
