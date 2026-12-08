# Shalltoo (Web)

Web-Version der Android-App Shalltoo: Bücher fotografieren, per Texterkennung (Deutsch) erfassen und vorlesen lassen. Läuft komplett im Browser, ohne Server.

## Veröffentlichen auf GitHub Pages

1. Neues Repository auf GitHub anlegen, z. B. `shalltoo`.
2. Den Inhalt dieses Ordners ins Repository hochladen (`index.html`, `manifest.webmanifest`, `icon.svg`, `.nojekyll`, `README.md`).
3. Im Repository auf **Settings → Pages** gehen.
4. Unter **Build and deployment** als Quelle **Deploy from a branch** wählen, Branch `main` und Ordner `/ (root)`.
5. Nach ein bis zwei Minuten ist die App unter `https://<dein-name>.github.io/shalltoo/` erreichbar.

Auf dem Handy die Seite öffnen und „Zum Startbildschirm hinzufügen“ wählen, dann startet sie wie eine App.

## Funktionen

- Bibliothek mit Covern, Autor, Klappentext und Lesestand
- Kamera-Erfassung mit verschiebbarer Trennlinie für Doppelseiten, alternativ Foto aus der Galerie
- OCR mit Tesseract.js (Deutsch), Bereinigung von Zeilenumbrüchen und Silbentrennung
- Seiten sortieren, löschen und Text nachkorrigieren
- Vorlesen mit Browser-Stimmen, Tempo, Tonhöhe, Satzmarkierung, Sprung zu jedem Satz und Auto-Weiterlesen
- Export und Import als JSON, kompatibel mit dem Backup der Android-App

## Hinweise

- **Datenspeicherung:** Alles liegt lokal im Browser (IndexedDB). Daten wandern nicht auf einen Server. Vor einem Gerätewechsel bitte per „Export“ sichern.
- **Kamera:** braucht HTTPS. GitHub Pages liefert HTTPS, daher funktioniert das out of the box.
- **Erster OCR-Lauf:** Tesseract und die deutschen Sprachdaten werden von jsDelivr geladen und dann im Browser zwischengespeichert. Danach geht es auch schneller.
- **Stimmen:** Welche Stimmen verfügbar sind, hängt vom Gerät und Browser ab. Chrome bietet meist gute Online-Stimmen, Safari die iOS-Stimmen.

## Bekannte Einschränkungen

- Keine automatische Schräglage-Korrektur (die Android-App hat sie). Schief fotografierte Seiten erkennt die OCR schlechter.
- Seitenfotos werden nicht gespeichert, nur der erkannte Text.
- Beim Import aus der Android-App gehen die Cover verloren, da das Backup sie nicht enthält.
- Kontrast-Vorverarbeitung funktioniert nur in Browsern mit Canvas-Filter-Unterstützung.
