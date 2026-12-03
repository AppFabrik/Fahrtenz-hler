QRaGo Fahrtenzähler – Neuaufbau

DATEIEN
- index.html
- manifest.json
- sw.js
- icons/icon-192.png
- icons/icon-512.png
- icons/icon-512-maskable.png

VERÖFFENTLICHUNG
1. ZIP entpacken.
2. Den INHALT des entpackten Ordners direkt in das Hauptverzeichnis des GitHub-Repositorys Fahrtenz-hler kopieren.
3. Vorhandene index.html, manifest.json und sw.js ersetzen.
4. Den Ordner icons vollständig hochladen/ersetzen.
5. Commit ausführen und GitHub Pages veröffentlichen lassen.

WICHTIG
- Die App muss über HTTPS geöffnet werden.
- Die Dateien müssen direkt unter https://appfabrik.github.io/Fahrtenz-hler/ erreichbar sein.
- Manifest: https://appfabrik.github.io/Fahrtenz-hler/manifest.json
- Service Worker: https://appfabrik.github.io/Fahrtenz-hler/sw.js
- Die Installation muss in einem vollwertigen Browser erfolgen, nicht in einem eingebetteten In-App-Fenster.
- Der Button „App installieren“ ist immer sichtbar. Wenn der Browser einen nativen Installationsdialog bereitstellt, startet er ihn. Andernfalls zeigt er die passende Anleitung zum Hinzufügen über das Browser-Menü.
- Zählerstände werden lokal auf dem jeweiligen Gerät gespeichert; keine Cloud-Synchronisierung.

STARTWERTE AUS DER ÜBERMITTELTEN STRICHLISTE
Sitzend 9 | Rollstuhl 3 | Tragestuhl 7 | Liegend 18 | Gesamt 37
