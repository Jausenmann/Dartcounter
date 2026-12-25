# Dartcounter

**Oche Cam**: Dart-Counter für 501 Double Out, der Treffer mit einer normalen Webcam erkennt. Eine einzige HTML-Datei, kein Build, keine Installation. Die Kamerabilder bleiben auf dem eigenen Rechner.

## Funktionen

- 1 bis 4 Spieler, Legs, Checkout-Vorschläge, 3-Dart-Durchschnitt, Punkteansage
- Trefferkennung mit einer Webcam (entwickelt mit einer Logitech C920)
- Automatische Kalibrierung, die kleinen Verschiebungen im Spiel folgt
- Würfe per Tipp aufs Board eintragen oder korrigieren, auch ohne Kamera
- Diagnose-Export, um falsch erkannte Würfe zu untersuchen

## Starten

1. `index.html` herunterladen und in Google Chrome öffnen.
2. **Kamera starten** klicken und den Zugriff erlauben. Das Board muss dabei leer sein.
3. Kurz warten, bis das Raster auf den Drähten liegt. Sonst **Automatisch kalibrieren** klicken oder unter **Kalibrieren** vier Punkte setzen.
4. **Spiel starten** und werfen. Nach dem Ziehen der Darts wechselt die App zum nächsten Spieler.

## Kamera aufhängen

- Schräg von der Seite oder von unten, etwa 30 bis 60° und 40 bis 70 cm vom Board entfernt
- Ganzes Board im Bild, Kamera fest montiert
- Gleichmäßiges Licht ohne harte Schatten

Beim ersten Mal kann die automatische Kalibrierung scheitern, wenn die Kamera ganz anders hängt als im voreingestellten Aufbau. Dann einmal die vier Punkte von Hand setzen.

## Tastatur

| Taste | Aktion |
| --- | --- |
| `M` | Miss |
| `Rücktaste` | Rückgängig |
| `Enter` | Aufnahme beenden |

## Diagnose

Falsche Würfe im Spiel korrigieren, dann **Einstellungen → Diagnose speichern**. Die Datei enthält Kamerabilder vom Board und wird deshalb per `.gitignore` nicht eingecheckt.
