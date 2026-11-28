# Song-Quiz

Errate Songs aus deiner eigenen Spotify-Playlist – nach 0,1 Sekunden, 0,5 Sekunden, 1 Sekunde und immer längeren Ausschnitten, bis du den Song erkennst.

## So spielst du

1. Öffne [exportify.net](https://exportify.net) und melde dich mit Spotify an.
2. Klicke bei deiner Playlist auf **Export**. Du bekommst eine `.csv`-Datei.
3. Öffne `index.html` im Browser und zieh die CSV-Datei hinein (mehrere Playlists gehen auch).
4. Drück auf Play, rate den Song oder überspring zur nächsten Stufe.

## Funktionen

- Stufen: 0,1 · 0,5 · 1 · 2 · 4 · 8 · 15 · 30 Sekunden (in `index.html` oben im Script änderbar: `const STUFEN = [...]`)
- Beim Überspringen oder bei einem falschen Tipp läuft der Song dort weiter, wo die letzte Stufe aufgehört hat
- Lautstärkeregler (wird gespeichert)
- Vorschläge beim Tippen aus der eigenen Playlist
- Punkte: je früher erraten, desto mehr Punkte
- Die Playlist bleibt im Browser gespeichert (localStorage)

## Wie es funktioniert

Exportify liefert nur Titel, Künstler und Spotify-URI, aber keine Audiodateien. Das Spiel sucht jeden Song deshalb über die kostenlose [iTunes Search API](https://performance-partners.apple.com/search-api) und spielt deren 30-Sekunden-Vorschau ab. Songs, die dort nicht gefunden werden, werden automatisch übersprungen.

Die iTunes-Suche erlaubt etwa 20 Anfragen pro Minute. Bei sehr schnellem Spielen kann es kurz zu Fehlern kommen. Dann hilft „Nochmal versuchen“.

## Hosten mit GitHub Pages

Settings → Pages → Source: „Deploy from a branch“ → Branch `main`, Ordner `/ (root)`. Danach läuft das Spiel unter `https://<benutzername>.github.io/song-quiz/`.

Alles läuft im Browser. Es gibt keinen Server und keine Abhängigkeiten.
