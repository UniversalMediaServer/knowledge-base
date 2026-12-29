# Audio Addict rádióhálózat

Az **Audio Addict Network** prémium internetes rádióállomások gyűjteménye, amely a következőket foglalja magában:

Classical Radio, Radio Tunes, Rock Radio, Jazz Radio, Zen Radio és DI.fm.

A paid **premium account** is required to access these radio stations. You only need to register on one of the sites, as the same username and password will grant access to all of them.

UMS automatically reads all available AudioAddict radio sites, their channels, and filters. The **Favorites** channel is also supported.

## Konfiguráció

Az AudioAddict támogatás engedélyezéséhez add hozzá a következő sorokat az `UMS.conf` fájlhoz:

```
# TRUE = az európai streamingkiszolgáló előnyben részesítése
audio_addict_europe = TRUE or FALSE

# Felhasználónév
audio_addict_user = USERNAME

# Jelszó
audio_addict_pass = PASSWORD
```

## Helye

The **Audio Addict Radio Network** folder is located within your media library. From there, you can browse and access all available stations directly.

## Műsorok és epizódok

Besides the live stations, DI.fm network offers an **Events** folder. It lists the upcoming shows, and
for a show that has already been broadcast it also offers the recording, so you can listen to it
afterwards.

Shows with a back catalogue get a folder of their own holding the older episodes. Some shows have
hundreds of them, so the folder is split into smaller groups, each labelled with the episode numbers
and dates it contains.

```
# Hány epizód kerüljön egy csoportba a további bontás előtt. Alapértelmezett érték: 20, minimum: 1.
audio_addict_episodes_per_container = 20
```

Building this list means asking the service for the events and for each show's episodes, which takes
a moment. UMS remembers the answer so that browsing and starting playback do not each pay for it
again:

```
# Mennyi ideig használja fel újra a műsorok és epizódok listáját (percben).
# Alapértelmezett érték: 60. A 0 érték beállításával minden alkalommal lekérdezi a szolgáltatást.
audio_addict_tree_cache_ttl_minutes = 60
```

A longer time makes browsing snappier, a shorter one picks up newly published episodes sooner. The
addresses UMS receives stay valid far longer than the default hour, so there is no need to keep this
value small.

## Élő adások címei

Audio Addict stations do not announce the current track inside the audio stream. UMS asks the
service instead and delivers the result to your player, so you still see what is playing. This is
described in [Internet radio and live titles](./internet-radio).

```
# Élő adások címeinek továbbítása az Audio Addict állomásokhoz. Alapértelmezés szerint bekapcsolva.
audio_addict_icy_metadata = TRUE
```

## Válogatott lejátszási listák

A válogatott lejátszási listák a fiókodban található zeneszámokat játsszák le egymás után. When the playlist reaches its end,
UMS can start over instead of stopping:

```
# A válogatott lejátszási lista újraindítása a végére érve. Alapértelmezés szerint kikapcsolva.
audio_addict_playlist_loop = FALSE
```

## Az összes beállítás áttekintése

| Beállítás                             | Alapértelmezett | Célja                                                    |
| ------------------------------------- | --------------- | -------------------------------------------------------- |
| `audio_addict_user`                   | —               | Fióknév                                                  |
| `audio_addict_pass`                   | —               | Jelszó                                                   |
| `audio_addict_europe`                 | `TRUE`          | Az európai streamingkiszolgáló előnyben részesítése      |
| `audio_addict_icy_metadata`           | `TRUE`          | Élő adások címeinek továbbítása a lejátszónak            |
| `audio_addict_episodes_per_container` | `20`            | Epizódok száma csoportonként a további bontás előtt      |
| `audio_addict_tree_cache_ttl_minutes` | `60`            | A műsor- és epizódlisták újrafelhasználásának időtartama |
| `audio_addict_playlist_loop`          | `FALSE`         | Válogatott lejátszási lista ismétlése a végére érve      |
