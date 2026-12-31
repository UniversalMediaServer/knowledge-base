# Lejátszási lista utasításai

A playlist entry is just an address. That is enough for a file on disk, where UMS can read the tags
and find the cover next to it, but not for an internet radio station: there is no file to read, so
artwork, rating and other details have nowhere to live.

Directives fill that gap. They are comment lines that carry the missing information along with the
entry, inside the playlist file itself.

## Az utasítások formátuma

Az utasítást **közvetlenül** az ahhoz tartozó bejegyzés fölé kell írni, ugyanúgy, ahogyan az `#EXTINF:` működik:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTIMG:https://example.com/stations/jazz.png
#EXTRATING:4
http://stream.example.com/jazz.mp3

#EXTINF:-1,Rock Radio
#EXTIMG:https://example.com/stations/rock.png
http://stream.example.com/rock.mp3
```

Mindegyikre ugyanazok a szabályok vonatkoznak:

- A directive applies to the **next entry only**. Several directives can precede the same entry, as
  above, and each entry needs its own lines.
- Only `.m3u` and `.m3u8` playlists. Other playlist formats have no place for them.
- Az utasítás nevének kis- és nagybetűs írásmódja nem számít: a `#EXTIMG:` és a `#extimg:` egyaránt működik.
- Minden más megjegyzéssor változatlan marad, így a fájlban elhelyezett saját megjegyzéseid is biztonságban vannak.

## Az utasítások

| Utasítás              | Mire vonatkozik?          | Célja                                                       |
| --------------------- | ------------------------- | ----------------------------------------------------------- |
| `#EXTIMG:`            | a következő bejegyzés     | Borítókép egy olyan bejegyzéshez, amelyhez nincs forrásfájl |
| `#EXTRATING:`         | a következő bejegyzés     | Az adott bejegyzés csillagos értékelése                     |
| `#EXTICYORDER:`       | a következő bejegyzés     | Egy rádióállomás élő adáscímének értelmezési módja          |
| `#RADIOBROWSERUUID:`  | a következő bejegyzés     | Az állomás azonosítása a RadioBrowser címtárában            |
| `#EXTPLAYLISTRATING:` | a teljes lejátszási lista | Magának a lejátszási listának a csillagos értékelése        |

### Borítóképek

`#EXTIMG:` takes an absolute address of a picture, which UMS downloads once and then uses for that
entry. See [How to add artwork](/guides/how-to-add-artwork) for the details and the accepted
forms.

### Értékelések

`#EXTRATING:` and `#EXTPLAYLISTRATING:` take a whole number from **0 to 5**. The first rates the
entry that follows it, the second rates the playlist as a whole and can stand anywhere in the file.

```text
#EXTPLAYLISTRATING:5
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTRATING:4
http://stream.example.com/jazz.mp3
```

A rating in the file is the **starting value**, not a running record: UMS applies it when the entry
is not rated yet and leaves an existing rating alone. So editing the file changes nothing for
something you have already rated in your control point — rate it there instead, and UMS updates the
line for you.

For a file on disk this is a convenience, because the rating is stored in the database and can also
be written into the file's tags. For a radio station it is the only durable home the rating has: it
is what lets the rating survive a rebuilt database and travel with the playlist when you copy it.

### Rádióállomások azonosítása

`#RADIOBROWSERUUID:` holds the identifier a station has in the RadioBrowser directory. With it, UMS
can look up additional details about the station instead of showing only what the stream itself
reveals. Control points that offer a station picker write this line themselves when you pick a
station, so there is rarely a reason to type it by hand.

### Címek sorrendje

`#EXTICYORDER:` controls whether a station's announcement is read as _Artist - Title_ or as
_Title - Station_. See [Internet radio and live titles](./internet-radio).

## Az UMS által írt utasítások

You do not have to edit playlists by hand. When your control point sets artwork, a rating or the
title order, UMS writes the corresponding line into the playlist file. Each directive is replaced
individually, so setting a cover never disturbs a rating and the other way round, and removing a
value removes just its line.

Artwork is only written after the picture has actually been loaded, so a broken address leaves the
file untouched instead of storing a dead link.
