# Chess Academy 7.0

Eine statische Schach-Lern- und Analyseanwendung für den Browser.

## Nutzung

Die Website läuft über GitHub Pages. Sie benötigt keine Anmeldung und speichert Partien, Trainingskarten und Einstellungen lokal im Browser (localStorage). PGN-Import/-Export und JSON-Backup sind enthalten.

## Stockfish

Die Schachengine Stockfish.js 19.0.2 (lite, single-thread) wird zur Laufzeit über jsDelivr geladen. Die Engine wird nicht in diesem Repository gebündelt. Dafür ist eine Internetverbindung zum CDN erforderlich. Es werden keine Partien oder Stellungen an den CDN-Anbieter gesendet; der Browser lädt lediglich die Engine-Dateien.

Stockfish.js ist ein eigenständiges Drittanbieterprojekt unter GNU GPLv3. Siehe [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) und die [GPLv3-Lizenz](https://www.gnu.org/licenses/gpl-3.0.html). Upstream: https://github.com/nmrugg/stockfish.js (Release v19.0.2).

## Lizenzen

Die ursprünglichen Chess-Academy-Projektdateien in diesem Repository stehen unter MIT; siehe [LICENSE](LICENSE). Diese Lizenz erstreckt sich nicht auf Stockfish.js oder andere Drittanbieterkomponenten.

## Lokal starten

Im Projektordner einen lokalen Webserver starten, z. B.:

```bash
python3 -m http.server 8000
```

Danach http://localhost:8000 öffnen. Die Anwendung sollte über HTTP(S), nicht durch direktes Öffnen der index.html, gestartet werden.
