# Taxi Pfeiffer – Fahrtenzähler (PWA)

## Veröffentlichung auf GitHub Pages
1. ZIP entpacken.
2. Den **Inhalt** des Ordners `qurago-fahrtenzaehler-installierbar` direkt in das veröffentlichte Verzeichnis des GitHub-Repositorys kopieren (nicht den übergeordneten Ordner als zusätzliche Ebene hochladen).
3. Änderungen committen und GitHub Pages veröffentlichen lassen.
4. Die veröffentlichte Seite über HTTPS in Samsung Internet öffnen.

## Installation auf Android / Samsung
- Wenn der Button „App installieren“ in der Seite erscheint, diesen antippen und bestätigen.
- Falls der Browser keinen Installationsbutton anbietet: Samsung Internet-Menü (≡) öffnen und „Seite hinzufügen zu“ bzw. „Installieren“ / „Startbildschirm“ auswählen. Die genaue Bezeichnung hängt von der Browser-Version ab.

## Wichtige technische Voraussetzungen
- Die App muss über HTTPS ausgeliefert werden (GitHub Pages erfüllt das).
- `index.html`, `manifest.json`, `sw.js` und der Ordner `icons` müssen im selben veröffentlichten Verzeichnis liegen.
- Nicht direkt als lokale HTML-Datei aus dem Dateimanager öffnen: Service Worker und PWA-Installation benötigen einen sicheren Web-Ursprung.
- Zählerstände werden lokal im Browser auf diesem Gerät gespeichert. Es gibt keine Cloud-Synchronisierung.

## Enthaltene Dateien
- index.html
- manifest.json
- sw.js
- icons/icon-192.png
- icons/icon-512.png
- icons/icon-512-maskable.png
