# So fügen Sie Bildmaterial hinzu

Sie können eigene Grafiken für Ordner und Wiedergabelisten hinzufügen, damit Ihr Frontend individuelle Miniaturansichten anstelle von generischen Standardbildern anzeigt.

In dieser Anleitung wird erklärt:

- Welche Bildformate werden unterstützt?
- Wie man Bilddateien benennt
- Wo sollen diese Dateien abgelegt werden?
- Was passiert, wenn das Bild einer Wiedergabeliste fehlt?

## Unterstützte Bildformate

UMS unterstützt folgende Bildformate für Ordner- und Wiedergabelisten-Cover:

- `webp`
- `png`
- `jpeg`
- `jpg`
- `bmp`
- `gif`

## Ordner

Um ein Titelbild für einen Ordner festzulegen, legen Sie eine Bilddatei mit dem Namen `folder.ext` in diesem Ordner ab.

Ersetzen Sie `.ext` durch eine der unterstützten Dateiendungen.

Beispiele:

- `folder.webp`
- `folder.jpg`
- `folder.png`

### Verwende vorhandene Dateinamen wie beispielsweise `cover.jpg`

Sie können alternative Namen für Ordnercover festlegen. Um nach `cover.jpg` oder `front.png` zu suchen, fügen Sie diese Zeile in die Datei `UMS.conf` in Ihrem UMS-Profilordner ein und starten Sie anschließend UMS neu.

```ini
folder_thumbnail_names = cover, front
```

Geben Sie die Namen ohne Dateiendungen ein und trennen Sie sie durch Kommas. Bei der Suche wird die Groß-/Kleinschreibung nicht berücksichtigt, daher passt `cover` auch zu `Cover.JPG`.

Bei dieser Einstellung sucht UMS zuerst nach `folder.*`, dann nach `cover.*`, anschließend nach `front.*` und schließlich nach
unterstützten Bildern, deren Dateiname `albumart` enthält. Lassen Sie das Feld leer, um die standardmäßige Suche nach
Ordner-Grafiken zu verwenden.

Das ausgewählte Bild kann auch als Ersatzbild für Titel im Ordner und für lokale
Wiedergabelisten im selben Verzeichnis dienen.

## Playlists

Um ein Titelbild für eine Wiedergabeliste festzulegen, verwenden Sie denselben Basisdateinamen wie für die Wiedergabelistendatei.

Beispiel:

- Playlist file: `Jazz.m3u8`
- Artwork file: `Jazz.jpg` (or `Jazz.webp`, `Jazz.png`, and so on)

Bei einer lokalen Wiedergabeliste überprüft UMS diese Quellen der Reihe nach.

1. Ein Bild mit genau dem gleichen Basisdateinamen wie die Wiedergabeliste, wie `Jazz.jpg` für `Jazz.m3u8`.
2.
3. Das Artwork des Verzeichnisses, das von `Ordner.*` kommen kann, ein Name in
   `folder_thumbnail_names`, oder ein `albumart` Bild.

## Beispiel-Ordnerstruktur

Als Referenz verwenden:

```text
Music/
|-- folder.jpg
|-- Jazz/
|   |-- folder.png
|   |-- Jazz.m3u8
|   |-- Jazz.jpg
|   |-- Smooth.m3u8
|   `-- smooth-track01.mp3
`-- Rock/
    |-- folder.webp
    |-- RockHits.m3u8
    `-- track01.mp3
```

In diesem Beispiel:

- `Music/folder.jpg` ist das Artwork für den `Music` Ordner oberster Ebene.
- `Music/Jazz/folder.png` is the artwork for the `Jazz` folder.
- `Music/Jazz/Jazz.jpg` is used for the `Jazz.m3u8` playlist.
- `Music/Jazz/Smooth.m3u8` has no matching `Smooth.*` image, so the `Jazz` folder artwork is used.

## Webstreams in einer Wiedergabeliste

Die obigen Namensregeln funktionieren, weil es eine Datei gibt, die das Bild nebeneinander stellt. An internet radio
station or any other web address listed in a playlist has no such file, so it needs a different way
to carry its artwork: a `#EXTIMG:` line that points at the picture.

Füge die Zeile direkt **über** den Eintrag ein, zu dem sie gehört – genau so, wie es bei `#EXTINF:` funktioniert. Es gilt nur für
den nächsten Eintrag, so dass jeder Stream seine eigene Linie erhält:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTIMG:https://example.com/stations/jazz-radio.png
http://stream.example.com/jazz.mp3

#EXTINF:-1,Rock Radio
#EXTIMG:https://example.com/stations/rock-radio.jpg
http://stream.example.com/rock.mp3
```

UMS lädt das Bild einmal herunter, speichert es und verwendet es für diesen Stream von nun an. Es wird nicht bei jedem Start erneut abgerufen.

What the line accepts:

- An **absolute** address. `https://example.com/cover.png` works, `cover.png` and `../art/cover.png`
  do not — a relative path is ignored and the stream keeps the default image.
- Eine `data:`-URI, falls Sie das Bild lieber in der Wiedergabelistendatei behalten möchten, anstatt es irgendwo zu hosten.
- Nur Wiedergabelisten im Format `.m3u` und `.m3u8`. Bei anderen Playlist-Formaten gibt es keinen Platz, um diese Zeile einzufügen.

Die Groß- und Kleinschreibung der Anweisung selbst spielt keine Rolle, sowohl `#EXTIMG:` als auch `#extimg:` funktionieren.

### UMS die Zeile für Sie schreiben lassen

Wenn Ihr Steuerelement das Coverbild eines Eintrags festlegen kann, müssen Sie die Wiedergabeliste nicht manuell bearbeiten.
UMS schreibt die Zeile `#EXTIMG:` erst dann in die Wiedergabelistendatei selbst, wenn das Bild erfolgreich geladen wurde — sodass bei einer fehlerhaften Adresse die Datei unverändert bleibt und kein toter Link gespeichert wird.

Da das Bildmaterial dann in der Wiedergabelisten-Datei und nicht nur in der Datenbank gespeichert ist, bleibt es auch bei einer
Neuerstellung der Datenbank erhalten und wird mit der Datei mitgenommen, wenn Sie die Wiedergabeliste an einen anderen Ort kopieren.
