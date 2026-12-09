---
{"dg-publish":true,"dg-permalink":"os/firefox-intel-mac-cpu","permalink":"/os/firefox-intel-mac-cpu/","dg-note-properties":{"publish":true}}
---


#firefox #macos #intel #cpu #energie

# Firefox auf Intel Macs – CPU-Verbrauch reduzieren

Firefox kann auf Intel-basierten Macs erhebliche CPU-Last erzeugen, besonders bei vielen offenen Tabs, animierten Inhalten oder einer nicht passenden Hardwarebeschleunigung. Dieser Artikel sammelt Einstellungen, um die CPU-Last zu senken.

## Zuerst messen: Wer verursacht die Last?

Bevor du etwas änderst, solltest du wissen, was überhaupt Last verursacht:

- **Firefox-Interner Task Manager:** `about:performance` und `about:processes` in die Adresszeile eingeben → zeigt Tabs, Erweiterungen und Web-Inhalte mit hohem Energieverbrauch an.
- **macOS:** Aktivitätsanzeige → Tab **Energie** → Spalten „Energieverbrauch“ bzw. „12 Std. Leistung“.

**Wichtig:** Ändere immer nur **eine Einstellung auf einmal**, starte Firefox neu und prüfe danach in der Aktivitätsanzeige, ob sich die CPU-Last verbessert hat.

## Firefox-Einstellungen über die Oberfläche

### Leistung
**Einstellungen → Allgemein → Leistung**
- Haken entfernen bei **„Empfohlene Einstellungen für Leistung verwenden“**
- **Inhaltsprozesse** herunterregeln (z. B. von 8 auf **2 oder 4**) – weniger parallele Prozesse bedeuten weniger CPU- und RAM-Last, dafür weniger Trennung zwischen einzelnen Tabs.
- **„Hardwarebeschleunigung verwenden, wenn verfügbar“**: einmal **aus**schalten und testen, dann wieder **ein**schalten und testen. Auf älteren Intel Macs kann je nach macOS-Version und Grafikchip beide Richtungen besser sein.

### Startseite
**Einstellungen → Startseite**
- „Neue Fenster öffnen mit“ und „Neue Tabs öffnen mit“ auf **„Leere Seite“ (about:blank)** stellen. Die Firefox-Startseite (Activity Stream) lädt bei jedem neuen Tab nach und belastet die CPU im Hintergrund.

### Datenschutz & Sicherheit
**Einstellungen → Datenschutz & Sicherheit → Tracking-Schutz**
- Auf **„Streng“** stellen. Dadurch werden viele Tracker-Skripte blockiert, die sonst im Hintergrund laufen und CPU kosten.

## about:config

Adresse `about:config` eingeben, „Risiko akzeptieren“ klicken. Die folgenden Einstellungen nacheinander ändern:

| Einstellung | Wert | Wirkung |
|---|---|---|
| `dom.ipc.processCount` | `2` oder `4` | Weniger Inhalts-Prozesse (spart CPU/RAM) |
| `browser.tabs.unloadOnLowMemory` | `true` | Nicht genutzte Tabs werden automatisch entladen |
| `browser.sessionhistory.max_total_viewers` | `0` oder `4`–`8` | Weniger bereits geschlossene Seiten im Speicher gehalten |
| `image.animation_mode` | `none` | Animierte GIFs/APNG stehen still |
| `extensions.pocket.enabled` | `false` | Pocket-Dienste deaktiviert |
| `toolkit.telemetry.enabled` | `false` | Telemetrie an Mozilla deaktiviert |
| `datareporting.healthreport.uploadEnabled` | `false` | Gesundheitsbericht nicht hochladen |
| `datareporting.policy.dataSubmissionEnabled` | `false` | Datenerhebung/Übermittlung deaktiviert |
| `browser.newtab.url` | `about:blank` | Neuer Tab lädt nichts nach |

Eine Änderung rückgängig machen: In `about:config` auf den Eintrag rechtsklicken → **Zurücksetzen**.

## Erweiterungen (optional)

- **uBlock Origin** – blockiert Werbung und Tracker-Skripte, senkt spürbar die CPU auf vielen Websites.
- **Auto Tab Discard** – entlädt Tabs im Hintergrund, die gerade nicht gebraucht werden.

## macOS-spezifisch

- **Systemeinstellungen → Batterie → Energiesparmodus** (bzw. „Niedrigenergiemodus“) aktivieren – das drosselt auch Hintergrund-Apps.
- Nicht viele Video-Tabs gleichzeitig laufen lassen. Auf Intel Macs ohne moderne Medien-Engine wird VP9/AV1 (YouTube 4K) oft softwareseitig dekodiert und belastet die CPU stark; H.264 bis 1080p läuft meist hardwarebeschleunigt.

## Was nicht getestet wurde

Diese Einstellungen hängen von der macOS-Version, dem konkreten Intel-Modell und den installierten Erweiterungen ab. Wenn Firefox nach einer `about:config`-Änderung instabil wird, setze den betreffenden Eintrag über das Kontextmenü → „Zurücksetzen“ auf den Standard zurück.