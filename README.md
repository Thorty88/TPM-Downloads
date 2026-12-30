# Th0rtys Printer Monitor

**TPM 0.1.7 · Windows x64** · [English](#english) · [Ko-fi](https://ko-fi.com/tflfilamentlager)

[**Setup herunterladen**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.7/TPM-0.1.7-Setup-x64.exe) · [Anleitung](https://github.com/Thorty88/TPM-Downloads/wiki/Anleitung) · [Versionshinweise](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.1.7)

Mit TPM siehst du zwei Bambu-Lab-Drucker gleichzeitig. Über den Kamerabildern stehen Auftrag, Arbeitsschritt und Fortschritt. Darunter vergleichst du Schicht, Laufzeit, Restzeit und Filamentmenge. Du kannst einen Drucker auf einen zweiten Monitor ziehen.

![TPM mit P3C und H2S, Beispieldaten](images/DE-meter-main015.png)

*Beispieldaten mit Testbildern. Links siehst du sieben Hotends, rechts beide AMS 2 Pro.*

### Neu in 0.1.7 · Shellys ohne Drucker

Du kannst eine oder mehrere Shelly-Steckdosen einrichten, auch wenn TPM keinen Drucker findet. Öffne **Einstellungen → Strommessung → Ohne Drucker**. Wähle **+ Neue Steckdose** und dann das gefundene Gerät oder gib seine lokale IP-Adresse ein. **Prüfen und speichern** zeigt Leistung und Zählerstand. TPM liest nur Daten und schaltet keine Steckdose.

Unter **Historie → Steckdosen** vergleichst du den Verbrauch aller oder einzelner Geräte. TPM erfasst ab 0.1.7 die Zeiten, in denen es läuft und die Steckdose erreicht. Der Zählerstand der Shelly kann ältere Messungen enthalten. Beim Entfernen bleiben die erfassten Werte erhalten. Die neue Einrichtung ohne Drucker wurde mit simulierten Geräten getestet.

![Steckdosen im Monatsvergleich mit Beispieldaten](images/DE-history017.png)

### Installation und erster Start

1. Lade die einzelne Setup-EXE für Windows x64 herunter. Die .NET-Laufzeit ist enthalten. Windows kann wegen des selbst ausgestellten Testzertifikats warnen. Bereits installiert? Nutze „Nach Updates suchen“ in TPM.
2. Öffne am Drucker **Einstellungen → Netzwerk → Nur LAN**. Lies IP und Zugangscode ab. „Nur LAN“ kann ausgeschaltet bleiben. Für das Kamerabild aktiviere auf unterstützten Geräten „Liveansicht im LAN-Modus“.
3. Wähle **Drucker hinzufügen** und prüfe das gefundene Gerät. Die [bebilderte Einrichtung](https://github.com/Thorty88/TPM-Downloads/wiki/DE-03) erklärt auch die manuelle Eingabe. F1 öffnet die Programmhilfe.

**Kein Treffer?** Klicke auf **Erneut suchen**. Über **Diagnose kopieren** kannst du das Suchprotokoll selbst weitergeben. TPM sendet es nicht automatisch. Wenn die manuelle Prüfung fehlschlägt, vergleiche die IP-Adresse mit der Anzeige am Drucker.

![Druckersuche ohne Treffer und Diagnose](images/DE-search-none016.png)

![Beispiel für IP, Zugangscode und LAN-Liveansicht](images/lan-display.png)

### Kamera und Druckdaten

Zoome am Mauszeiger bis 5× und verschiebe den Ausschnitt mit gedrückter mittlerer Maustaste. Ein Klick auf den Zoomfaktor setzt das Bild zurück. Beim Minimieren pausiert das Video. [Kein Livebild?](https://github.com/Thorty88/TPM-Downloads/wiki/DE-12)

![Vollbild mit Zoom und Statusdaten](images/DE-zoom014.png)

Die hervorgehobene Nummer hinter „Düse“ zeigt beim P3C das aufgenommene Hotend. Das Symbol **≈** kennzeichnet geschätzte Zeiten. Unter dem eingekreisten **i** findest du die letzte Statusmeldung und, sofern verfügbar, die Betriebsstunden.

### Strommessung und Druckhistorie

Ordne jedem Drucker eine Messsteckdose zu. Im Hauptfenster stehen die aktuelle Leistung in Watt und der Verbrauch des Druckauftrags in kWh. Die Statistik trennt den Druckverbrauch vom Gesamtverbrauch. Filtere nach Tag, Monat, Jahr oder eigenem Zeitraum. Ein Klick auf die Wattzahl zeigt weitere Messwerte. In der **Historie** über den Einstellungen findest du Leistungsspitzen mit Uhrzeit, Ereignisse und die Kosten je Druck zum aktuellen Strompreis.

**Beim Update beachten** – TPM unterstützt ab 0.1.6 ausschließlich Shelly. LEDVANCE-Zuordnungen entfallen. Die bisherige Historie und Shelly-Zuordnungen bleiben erhalten. Erkennung und Messwerte wurden mit einem Shelly Plug M Gen3 ohne Passwort geprüft. Die RPC-Anmeldung wurde simuliert.

![Historie und Statistik · Beispieldaten](images/DE-statistics1016.png)

[Strommessung](https://github.com/Thorty88/TPM-Downloads/wiki/DE-15) · [Historie und Statistik](https://github.com/Thorty88/TPM-Downloads/wiki/DE-16)

### Welche Drucker wurden getestet?

[Kompatibilität](https://github.com/Thorty88/TPM-Downloads/wiki/DE-17)

**Am Gerät getestet** · P3C mit AMS 3P und H2S mit zwei AMS 2 Pro. Geprüft wurden Livebild und Statusdaten. Andere Ausstattungen können sich anders verhalten.

**Noch nicht am Gerät getestet** · A1 mini, A1, A2L, P1P, P1S, P2S, H3C, X1, X1 Carbon, X1E, X2D, H2C, H2D, H2D Pro.

Für diese Modelle sind wir auf Rückmeldungen aus der Community angewiesen. Wird dein Drucker erkannt? Funktionieren Livebild, Temperaturen und Filamentanzeige? Auch wenn alles klappt, hilft uns ein kurzer Bericht mit Druckermodell, TPM-Version, Firmware und angeschlossenen AMS. Fehlt dein Modell in der Liste, melde dich ebenfalls gern.

[Beim Testen helfen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml) · [Fehler melden](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Idee einreichen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

Issues sind öffentlich. Entferne Zugangscodes, IP-Adressen und Seriennummern auch aus Bildern.

## English

[**Download TPM 0.1.7 for Windows x64**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.1.7/TPM-0.1.7-Setup-x64.exe) · [Guide](https://github.com/Thorty88/TPM-Downloads/wiki/Guide) · [Release notes](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.1.7)

Monitor two Bambu Lab printers side by side. See the job, current step and progress above each video. Compare layers, elapsed time, remaining time and filament usage below. Detach a printer to move it to another monitor.

![TPM with sample data and test images for P3C and H2S](images/EN-meter-main015.png)

### New in 0.1.7 · Shelly meters without a printer

Set up one or more Shelly meters even when TPM cannot find a printer. Open **Settings → Power → Without printer**. Choose **+ New outlet** and select a discovered device or enter its local IP address. **Check and save** shows current power and meter total. TPM only reads data and never switches an outlet.

In **History → Outlets**, compare energy use for all outlets or filter by device. Starting with 0.1.7, TPM records intervals when it is running and can reach the meter. The Shelly total may include earlier usage. Removing an outlet keeps its history. The new standalone setup was tested with simulated devices.

![Monthly outlet comparison with sample data](images/EN-history017.png)

### Getting started

1. Download the single setup EXE with the .NET runtime included. Windows may warn about the self-signed test certificate. If TPM is already installed, use Check for updates.
2. On the printer, go to **Settings → Network → LAN Only**. Read the IP address and access code. LAN Only can stay off. Enable live view in LAN mode for video on supported printers.
3. Select **Add printer** and verify the detected device. The [illustrated setup guide](https://github.com/Thorty88/TPM-Downloads/wiki/EN-03) also covers manual entry. Press F1 for help.

**No printers found?** Select **Search again**. Use **Copy diagnostics** to share the discovery log yourself. TPM never sends it automatically. If the manual check fails, compare the IP address with the one displayed on your printer.

![Discovery with no results and diagnostics](images/EN-search-none016.png)

![Example IP address, access code and LAN live view](images/lan-display.png)

### Video and print data

Zoom up to 5× at the pointer. Hold the middle mouse button to pan. Click the zoom indicator to reset. Video pauses when minimized. [No live video?](https://github.com/Thorty88/TPM-Downloads/wiki/EN-12)

![Fullscreen video controls and zoom indicator](images/EN-zoom014.png)

The highlighted number next to Nozzle identifies the active P3C hotend. **≈** marks estimated times. Click the circled **i** for the last status report and operating hours when available.

### Power and print history

Assign a metering plug to each printer. See current power in watts and energy per job in kWh. Filter by day, month, year or a custom date range and compare printing energy with total energy. Click the watt reading for more details. Open **History** above Settings for timestamped power peaks, events and job costs at the current electricity rate.

**Upgrading** – Starting with 0.1.6, TPM supports Shelly only. LEDVANCE assignments are removed. Existing history and Shelly assignments are retained. Discovery and readings were tested with a Shelly Plug M Gen3 without a password. RPC sign-in was simulated.

![History and statistics · Sample data](images/EN-statistics1016.png)

[Power monitoring](https://github.com/Thorty88/TPM-Downloads/wiki/EN-15) · [History and statistics](https://github.com/Thorty88/TPM-Downloads/wiki/EN-16)

### Which printers have been tested?

[Compatibility](https://github.com/Thorty88/TPM-Downloads/wiki/EN-17)

**Tested on hardware** · P3C with AMS 3P and H2S with two AMS 2 Pro units. We checked live video and status reports. Other configurations may behave differently.

**Not yet tested on hardware** · A1 mini, A1, A2L, P1P, P1S, P2S, H3C, X1, X1 Carbon, X1E, X2D, H2C, H2D, H2D Pro.

We rely on community feedback for these models. Does TPM detect your printer? Do live video, temperatures and filament readings work? Even if everything works, please tell us your printer model, TPM version, firmware and connected AMS units. Reports for unlisted models are welcome too.

[Help test a printer](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml) · [Report a bug](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Suggest an improvement](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

Issues are public. Remove access codes, IP addresses and serial numbers from text and screenshots.

---

TPM 0.1.7 · Avalonia · Windows Media Foundation · [Ko-fi](https://ko-fi.com/tflfilamentlager)
