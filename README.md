# Th0rtys Printer Monitor

**TPM 0.2.3 · Windows x64** · [English](#english) · [Ko-fi](https://ko-fi.com/tflfilamentlager)

[**Setup herunterladen**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.2.3/TPM-0.2.3-Setup-x64.exe) · [Anleitung](https://github.com/Thorty88/TPM-Downloads/wiki/Anleitung) · [Versionshinweise](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.2.3)

Mit TPM siehst du zwei Bambu-Lab-Drucker gleichzeitig. Über den Kamerabildern stehen Auftrag, Arbeitsschritt und Fortschritt. Darunter vergleichst du Schicht, Laufzeit, Restzeit und Filamentmenge. Du kannst einen Drucker auf einen zweiten Monitor ziehen.

![TPM mit P3C und H2S, Beispieldaten](images/DE-meter-main015.png)

*Beispieldaten mit Testbildern. Links siehst du sieben Hotends, rechts beide AMS 2 Pro.*

### Neu in 0.2.3 · Stromverbrauch und Updatehinweise

In der [Druckhistorie](https://github.com/Thorty88/TPM-Downloads/wiki/DE-16) zeigen kWh mit Sternchen (\*) an, dass nur ein Teil des Stromverbrauchs erfasst wurde. Zeige auf den Wert oder öffne die Auftragsdetails, um die Messlücke zu sehen. Die Kosten beziehen sich auf den erfassten Anteil. Der Durchschnitt enthält nur vollständig gemessene erfolgreiche Drucke.

Ein Klick auf die Versionsnummer öffnet das [Updatefenster](https://github.com/Thorty88/TPM-Downloads/wiki/DE-13). Die Installation bestätigst du separat. Das Ergebnis erscheint links bei den [Wartungshinweisen](https://github.com/Thorty88/TPM-Downloads/wiki/DE-19). Mit × entfernst du den Eintrag.

![Wartung · Beispieldaten](images/DE-maintenance021.png)

### Historie und Statistik

Unter **Drucker → Historie → Statistik** findest du jetzt die Filamentstrecke in Metern neben dem Gewicht in Gramm. Die Tabelle zeigt die bekannten Slicerwerte erfolgreicher Drucke je Drucker und insgesamt. Unter **Druckaufträge** bleiben die Spalten auch bei langen Namen ausgerichtet. Fahre mit der Maus über den gekürzten Namen, um ihn vollständig zu lesen. [Historie und Statistik](https://github.com/Thorty88/TPM-Downloads/wiki/DE-16)

![Filamentstrecke je Drucker · Beispieldaten](images/DE-statistics020.png)

### 46 Erfolge in 13 Kategorien

Klicke links auf den Pokal, um deine Erfolge zu sehen. Bei jeder offenen Stufe siehst du, wie viel dir noch fehlt. Auf Wunsch meldet TPM neue Erfolge, bis du den Hinweis über × schließt.

Bei älteren Drucken zählen die bereits gespeicherten Angaben. TPM ergänzt fehlende Filamentlängen nicht rückwirkend. [So zählen deine Drucke](https://github.com/Thorty88/TPM-Downloads/wiki/DE-18)

![Erfolge · Beispieldaten](images/DE-achievements0110.png)

### Düsenfarben beim P3C und H3C

Düse 3 kühlt von **210 auf 107 °C** ab. Rahmen und Temperatur sind jetzt blau. Von **104 bis 110 °C** ist die Düse im Zielbereich und wird grün. Die gerade druckende Düse 2 bleibt rot.

![P3C mit sieben Hotends und abkühlender Düse 3 · Beispieldaten](images/DE-nozzle019.png)

[Alle Temperaturfarben mit Beispielen](https://github.com/Thorty88/TPM-Downloads/wiki/DE-08)

### Drucker und Strom

Die Seitenleiste hat jetzt zwei Bereiche mit eigener **Übersicht** und **Historie**. Unter **Strom** siehst du die aktuelle Gesamtleistung, den heutigen Verbrauch und die Kosten. Bei jeder Steckdose stehen Watt, Tagesverbrauch und Zählerstand in kWh. Die Historie öffnet sich direkt im Hauptfenster. Mit **Zurück** kommst du zur passenden Übersicht.

![Stromübersicht mit zwei Druckern und einer gemeinsamen Lüftung · Beispieldaten](images/DE-power018.png)

**Druckerversorgung schützen**
Ordne die Stromversorgung unter **Einstellungen → Strommessung** dem richtigen Drucker zu. Nur dann verlangt TPM zum Ausschalten eine aktuelle Leerlaufmeldung und deine Bestätigung. Steckdosen mit der Zuordnung **Ohne Drucker** lassen sich direkt schalten.

**Lüftung einrichten**
Speichere die Lüftung als **Shelly RPC · Switch** mit **Ohne Drucker**. Unter **Strom → Übersicht → Bei Druckstart einschalten** wählst du die Steckdose je Drucker aus, trägst den Nachlauf in Minuten ein und speicherst. Die Automatik ist anfangs deaktiviert. Bei 0 Minuten bleibt die Lüftung an. Teilen sich zwei Drucker eine Lüftung, gilt das späteste Nachlaufende. Lass TPM geöffnet. Nur von TPM automatisch eingeschaltetes Zubehör wird automatisch ausgeschaltet.

Die Schaltfunktionen wurden mit simulierten Geräten geprüft. Rückmeldungen zum Einsatz mit echten Shellys sind [auf GitHub willkommen](https://github.com/Thorty88/TPM-Downloads/issues).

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

Ordne jedem Drucker eine Messsteckdose zu. Im Hauptfenster stehen die aktuelle Leistung in Watt und der Verbrauch des Druckauftrags in kWh. Die Statistik trennt den Druckverbrauch vom Gesamtverbrauch. Filtere nach Tag, Monat, Jahr oder eigenem Zeitraum. Ein Klick auf die Wattzahl zeigt weitere Messwerte. Unter **Drucker → Historie** findest du Leistungsspitzen mit Uhrzeit, Ereignisse und die Kosten je Druck zum aktuellen Strompreis.

**Beim Update beachten** – TPM unterstützt ab 0.1.6 ausschließlich Shelly. LEDVANCE-Zuordnungen entfallen. Die bisherige Historie und Shelly-Zuordnungen bleiben erhalten. Erkennung und Messwerte wurden mit einem Shelly Plug M Gen3 ohne Passwort geprüft. Die RPC-Anmeldung wurde simuliert.

![Gekürzter Auftragsname · Beispieldaten](images/DE-jobs020.png)

[Strommessung](https://github.com/Thorty88/TPM-Downloads/wiki/DE-15) · [Historie und Statistik](https://github.com/Thorty88/TPM-Downloads/wiki/DE-16)

### Welche Drucker wurden getestet?

[Kompatibilität](https://github.com/Thorty88/TPM-Downloads/wiki/DE-17)

**Am Gerät getestet** · P3C mit AMS 3P und H2S mit zwei AMS 2 Pro. Geprüft wurden Livebild und Statusdaten. Andere Ausstattungen können sich anders verhalten.

**Noch nicht am Gerät getestet** · A1 mini, A1, A2L, P1P, P1S, P2S, H3C, X1, X1 Carbon, X1E, X2D, H2C, H2D, H2D Pro.

Für diese Modelle sind wir auf Rückmeldungen aus der Community angewiesen. Wird dein Drucker erkannt? Funktionieren Livebild, Temperaturen und Filamentanzeige? Auch wenn alles klappt, hilft uns ein kurzer Bericht mit Druckermodell, TPM-Version, Firmware und angeschlossenen AMS. Fehlt dein Modell in der Liste, melde dich ebenfalls gern.

[Beim Testen helfen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml) · [Fehler melden](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Idee einreichen](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

Issues sind öffentlich. Entferne Zugangscodes, IP-Adressen und Seriennummern auch aus Bildern.

## English

[**Download TPM 0.2.3 for Windows x64**](https://github.com/Thorty88/TPM-Downloads/releases/download/v0.2.3/TPM-0.2.3-Setup-x64.exe) · [Guide](https://github.com/Thorty88/TPM-Downloads/wiki/Guide) · [Release notes](https://github.com/Thorty88/TPM-Downloads/releases/tag/v0.2.3)

Monitor two Bambu Lab printers side by side. See the job, current step and progress above each video. Compare layers, elapsed time, remaining time and filament usage below. Detach a printer to move it to another monitor.

![TPM with sample data and test images for P3C and H2S](images/EN-meter-main015.png)

### New in 0.2.3 · Energy readings and update notices

In [print history](https://github.com/Thorty88/TPM-Downloads/wiki/EN-16), an asterisk (\*) beside kWh marks a partial energy reading. Hover over the value or open the job details to check for gaps. Costs cover only recorded energy. The average includes only successful jobs with complete readings.

Click the version number once to open the [update window](https://github.com/Thorty88/TPM-Downloads/wiki/EN-13). Confirm installation separately. The result appears alongside [maintenance notices](https://github.com/Thorty88/TPM-Downloads/wiki/EN-19) in the sidebar. Use × to dismiss it.

![Maintenance · Sample data](images/EN-maintenance021.png)

### History and statistics

In **Printers → History → Statistics**, you can now see filament length in metres alongside weight in grams. The table totals available slicer values for successful prints by printer and across all printers. In **Print jobs**, long names stay in their column. Hover over a shortened name to read it in full. [History and statistics](https://github.com/Thorty88/TPM-Downloads/wiki/EN-16)

![Filament length by printer · Sample data](images/EN-statistics020.png)

### 46 achievements in 13 categories

Select the trophy in the sidebar to see your achievements. Each pending milestone shows how far you have to go. Optional notifications stay visible until you dismiss them with ×.

Older prints count with their recorded data. TPM does not fill in missing filament lengths retroactively. [How your prints count](https://github.com/Thorty88/TPM-Downloads/wiki/EN-18)

![Achievements · Sample data](images/EN-achievements0110.png)

### P3C and H3C nozzle colours

Nozzle 3 is cooling from **210 to 107 °C**. Its border and temperature are now blue. At **104 to 110 °C**, the nozzle is within range and turns green. Nozzle 2 stays red while printing.

![P3C with seven hotends and nozzle 3 cooling · Sample data](images/EN-nozzle019.png)

[All nozzle colours with examples](https://github.com/Thorty88/TPM-Downloads/wiki/EN-08)

### Printers and Power

Each sidebar section has its own **Overview** and **History**. **Power** shows combined live power, today's energy and costs. Each outlet shows watts, daily energy and the meter total in kWh. History opens inside the main window. Select **Back** to return to the corresponding overview.

![Power overview with printers and a ventilation outlet · Sample data](images/EN-power018.png)

**Protect printer power**
Assign each printer supply to the correct printer under **Settings → Power**. Only then does TPM require a current idle report and confirmation before switching it off. Outlets saved with **Without printer** can be switched directly.

**Set up ventilation**
Save the fan as **Shelly RPC · Switch** with **Without printer**. Under **Power → Overview → Switch on at print start**, choose the outlet for each printer, enter the run-on time in minutes and save. Automation is disabled by default. Zero minutes leaves the fan on. If two printers share a fan, the last timer determines when it stops. Keep TPM open. Automatic switch-off only applies to accessories that TPM turned on automatically.

Switching has been tested with simulated devices. Please [share your experience with physical Shellys on GitHub](https://github.com/Thorty88/TPM-Downloads/issues).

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

Assign a metering plug to each printer. See current power in watts and energy per job in kWh. Filter by day, month, year or a custom date range and compare printing energy with total energy. Click the watt reading for more details. Open **Printers → History** for timestamped power peaks, events and job costs at the current electricity rate.

**Upgrading** – Starting with 0.1.6, TPM supports Shelly only. LEDVANCE assignments are removed. Existing history and Shelly assignments are retained. Discovery and readings were tested with a Shelly Plug M Gen3 without a password. RPC sign-in was simulated.

![Shortened job name · Sample data](images/EN-jobs020.png)

[Power monitoring](https://github.com/Thorty88/TPM-Downloads/wiki/EN-15) · [History and statistics](https://github.com/Thorty88/TPM-Downloads/wiki/EN-16)

### Which printers have been tested?

[Compatibility](https://github.com/Thorty88/TPM-Downloads/wiki/EN-17)

**Tested on hardware** · P3C with AMS 3P and H2S with two AMS 2 Pro units. We checked live video and status reports. Other configurations may behave differently.

**Not yet tested on hardware** · A1 mini, A1, A2L, P1P, P1S, P2S, H3C, X1, X1 Carbon, X1E, X2D, H2C, H2D, H2D Pro.

We rely on community feedback for these models. Does TPM detect your printer? Do live video, temperatures and filament readings work? Even if everything works, please tell us your printer model, TPM version, firmware and connected AMS units. Reports for unlisted models are welcome too.

[Help test a printer](https://github.com/Thorty88/TPM-Downloads/issues/new?template=01-druckertest.yml) · [Report a bug](https://github.com/Thorty88/TPM-Downloads/issues/new?template=02-fehler.yml) · [Suggest an improvement](https://github.com/Thorty88/TPM-Downloads/issues/new?template=03-idee.yml)

Issues are public. Remove access codes, IP addresses and serial numbers from text and screenshots.

---

TPM 0.2.3 · Avalonia · Windows Media Foundation · [Ko-fi](https://ko-fi.com/tflfilamentlager)
