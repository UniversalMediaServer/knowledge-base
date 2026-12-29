# Internetes rádió és élő adáscímek

An internet radio station does not only send audio, it also announces the track it is playing right
now. UMS picks that announcement up and passes it on, so your control point can show what is
currently on air instead of just the station name.

Ez a lejátszási listához hozzáadott rádióstreamekkel és az [Audio Addict Network](./audio-addict) állomásaival is működik.

## Hogyan jut el a cím a lejátszódhoz?

A cím kétféleképpen juthat el a lejátszóhoz; az UMS mindig az adott helyzetnek megfelelőt használja:

- Azok a lejátszók, amelyek sávon belüli metaadatokat kérnek, a hangfolyamba ágyazva kapják meg a címet, ahogyan az internetes rádiózásban ez megszokott.
- Azoknál a lejátszóknál, amelyek nem kérnek ilyen adatokat: mivel az UMS maga olvassa ki a közlést,
  és külön továbbítja azt a vezérlőeszköznek, az élő adás címe akkor is megjelenik, ha a lejátszó
  egyáltalán nem ismeri a rádiós metaadatokat.

There is one case without live titles: if UMS has to **transcode** the stream for your player, the
title cannot be woven in, because the transcoder produces the audio and knows nothing about the
station's announcements. Streams that play directly — which is the normal case for MP3 and AAC
stations — are unaffected.

## A közlés értelmezése

Stations announce a single line of text, and there is no rule that says which part is the artist.
The common convention is:

```text
Miles Davis - So What
```

Egyes állomások azonban a végére teszik az állomás nevét:

```text
So What - Jazz Radio on example.com
```

Taken as "artist first", the second line would list _So What_ as the artist. UMS therefore looks at
the part after the last dash and treats it as a station name, not an artist, when any of these
applies:

- webcímre emlékeztető részt tartalmaz, például `example.com`
- hasonlít arra az állomásnévre, amelyet az UMS már ismer a lejátszási listádból
- hasonlít a stream címében szereplő kiszolgáló nevére, az olyan általános részek figyelmen kívül hagyásával, mint a `stream`, a `listen` vagy a `radio`

Ha egyik feltétel sem teljesül, az első részt tekinti előadónak, az általános szokásnak megfelelően.

## Egy állomás besorolásának kézi javítása

The rules above get it right for most stations, but a station can always break them — a show name
at the end, an unusual separator, or an artist whose name happens to contain a domain. For those,
tell UMS explicitly with an `#EXTICYORDER:` line in the playlist, directly above the stream:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTICYORDER:title-first
http://stream.example.com/jazz.mp3
```

| Érték          | Jelentés                                                       |
| -------------- | -------------------------------------------------------------- |
| `auto`         | Decide automatically, as described above. This is the default. |
| `artist-first` | Always read the announcement as _Artist - Title_.              |
| `title-first`  | Always read it as _Title - Station_.                           |

An unknown value is treated as `auto`. The setting applies to that one station; see
[Playlist directives](./playlist-directives) for how such lines work in general.

Ha a vezérlőeszközöd lehetővé teszi a sorrend hallgatás közbeni módosítását, ugyanígy megadhatja ezt az értéket az UMS-nek, az UMS pedig beírja azt a lejátszási lista fájljába, így a választás újraindítás után is megmarad.

## Audio Addict állomások

Stations of the Audio Addict Network do not announce their titles in the stream. Az UMS ehelyett lekérdezi a szolgáltatástól az éppen lejátszott zeneszámot, majd ugyanúgy továbbítja azt, így kívülről nézve a működés teljesen azonos.

```
# Élő adáscímek küldése az Audio Addict állomásaihoz. Alapértelmezés szerint bekapcsolva.
audio_addict_icy_metadata = TRUE
```

Kapcsold ki ezt a beállítást, ha valamelyik lejátszód nem megfelelően kezeli a sávon belüli metaadatokat; a vezérlőeszköznek külön továbbított címeket ez nem érinti.
