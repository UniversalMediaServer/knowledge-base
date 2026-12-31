# Internetes rádió és élő adáscímek

Egy internetes rádióállomás nemcsak hangot továbbít, hanem azt is közli, hogy éppen melyik zeneszám szól. Az UMS átveszi és továbbítja ezt az információt, így a vezérlőeszközöd nem csupán az állomás nevét, hanem az éppen hallható zeneszámot is meg tudja jeleníteni.

Ez a lejátszási listához hozzáadott rádióstreamekkel és az [Audio Addict Network](./audio-addict) állomásaival is működik.

## Hogyan jut el a cím a lejátszódhoz?

A cím kétféleképpen juthat el a lejátszóhoz; az UMS mindig az adott helyzetnek megfelelőt használja:

- Azok a lejátszók, amelyek sávon belüli metaadatokat kérnek, a hangfolyamba ágyazva kapják meg a címet, ahogyan az internetes rádiózásban ez megszokott.
- Azoknál a lejátszóknál, amelyek nem kérnek ilyen adatokat: mivel az UMS maga olvassa ki a közlést,
  és külön továbbítja azt a vezérlőeszköznek, az élő adás címe akkor is megjelenik, ha a lejátszó
  egyáltalán nem ismeri a rádiós metaadatokat.

Egyetlen esetben nem jelennek meg az élő adás címei: ha az UMS-nek **át kell kódolnia** a streamet a lejátszód számára. Ilyenkor a cím nem illeszthető be a hangfolyamba, mert az átkódoló állítja elő a hangot, és nem ismeri az állomás közléseit. A közvetlenül lejátszott streameket – ami az MP3- és AAC-állomásoknál a megszokott eset – ez nem érinti.

## A közlés értelmezése

Az állomások egyetlen szövegsorban közlik az aktuális műsorszám adatait, de nincs olyan szabály, amely meghatározná, hogy a sor melyik része az előadó neve.
Az általánosan elterjedt forma a következő:

```text
Miles Davis - So What
```

Egyes állomások azonban a végére teszik az állomás nevét:

```text
So What – Jazz Radio az example.com oldalon
```

Ha az „előadó először” szabályt követnénk, a második sorban a _So What_ szerepelne előadóként. Ezért az UMS megvizsgálja az utolsó kötőjel utáni részt, és állomásnévként, nem pedig előadóként kezeli, ha az alábbi feltételek bármelyike teljesül:

- webcímre emlékeztető részt tartalmaz, például `example.com`
- hasonlít arra az állomásnévre, amelyet az UMS már ismer a lejátszási listádból
- hasonlít a stream címében szereplő kiszolgáló nevére, az olyan általános részek figyelmen kívül hagyásával, mint a `stream`, a `listen` vagy a `radio`

Ha egyik feltétel sem teljesül, az első részt tekinti előadónak, az általános szokásnak megfelelően.

## Egy állomás besorolásának kézi javítása

A fenti szabályok a legtöbb állomásnál megfelelően működnek, de előfordulhat, hogy egy állomás eltér ezektől – például a műsor nevét teszi a sor végére, szokatlan elválasztót használ, vagy az előadó nevében véletlenül egy internetes tartománynév szerepel. Ilyen esetekben a lejátszási listában, közvetlenül a stream címe fölött elhelyezett `#EXTICYORDER:` sorral egyértelműen megadhatod az UMS-nek a kívánt értelmezést:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTICYORDER:title-first
http://stream.example.com/jazz.mp3
```

| Érték            | Jelentés                                                                        |
| ---------------- | ------------------------------------------------------------------------------- |
| `auto`           | Automatikus értelmezés a fent leírtak szerint. Ez az alapértelmezett beállítás. |
| `előadó először` | Always read the announcement as _Artist - Title_.                               |
| `cím először`    | Always read it as _Title - Station_.                                            |

Az ismeretlen értékeket az UMS `auto` értékként kezeli. Ez a beállítás csak az adott állomásra vonatkozik. Az ilyen sorok általános működéséről a Lejátszási lista utasításai című részben olvashatsz.

Ha a vezérlőeszközöd lehetővé teszi a sorrend hallgatás közbeni módosítását, ugyanígy megadhatja ezt az értéket az UMS-nek, az UMS pedig beírja azt a lejátszási lista fájljába, így a választás újraindítás után is megmarad.

## Audio Addict állomások

Az Audio Addict Network állomásai nem közlik a zeneszámok címét a streamben. Az UMS ehelyett lekérdezi a szolgáltatástól az éppen lejátszott zeneszámot, majd ugyanúgy továbbítja azt, így kívülről nézve a működés teljesen azonos.

```
# Élő adáscímek küldése az Audio Addict állomásaihoz. Alapértelmezés szerint bekapcsolva.
audio_addict_icy_metadata = TRUE
```

Kapcsold ki ezt a beállítást, ha valamelyik lejátszód nem megfelelően kezeli a sávon belüli metaadatokat; a vezérlőeszköznek külön továbbított címeket ez nem érinti.
