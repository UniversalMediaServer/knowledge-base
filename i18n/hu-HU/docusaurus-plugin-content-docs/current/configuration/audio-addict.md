# Audio Addict rádióhálózat

Az **Audio Addict Network** prémium internetes rádióállomások gyűjteménye, amely a következőket foglalja magában:

Classical Radio, Radio Tunes, Rock Radio, Jazz Radio, Zen Radio és DI.fm.

A rádióállomások eléréséhez fizetős **prémium fiók** szükséges. Elegendő az egyik weboldalon regisztrálni, mivel ugyanaz a felhasználónév és jelszó mindegyik szolgáltatás eléréséhez használható.

Az UMS automatikusan beolvassa az összes elérhető AudioAddict rádióoldalt, azok csatornáit és szűrőit. A **Kedvencek** csatorna is támogatott.

## Konfiguráció

Az AudioAddict támogatás engedélyezéséhez add hozzá a következő sorokat az UMS.conf fájlhoz:

```
# TRUE = az európai streaming szerver előnyben részesítése
audio_addict_europe = TRUE or FALSE

# Felhasználónév
audio_addict_user = USERNAME

# Jelszó
audio_addict_pass = PASSWORD
```

## Helye

Az **Audio Addict Radio Network** mappa a médiatáradon belül található. Innen közvetlenül böngészheted és elérheted az összes elérhető rádióállomást.

## Műsorok és epizódok

Az élő rádióállomások mellett a DI.fm hálózat egy **Események** mappát is kínál. A listában a közelgő műsorok szerepelnek, a már sugárzott műsorokhoz pedig a felvétel is elérhető, így később is meghallgathatod őket.

Azok a műsorok, amelyek korábbi epizódokkal is rendelkeznek, külön mappát kapnak, amelyben a régebbi adások találhatók. Egyes műsoroknak több száz epizódjuk is van, ezért a mappa kisebb csoportokra van bontva. Ezek elnevezése az általuk tartalmazott epizódok sorszámát és dátumát tünteti fel.

```
# Hány epizód kerüljön egy csoportba a további bontás előtt. Alapértelmezett érték: 20, minimum: 1.
audio_addict_episodes_per_container = 20
```

A lista összeállításához a szolgáltatástól le kell kérni az eseményeket, valamint minden műsor epizódjait is, ami némi időt vesz igénybe. Az UMS eltárolja a lekérdezés eredményét, így a böngészés és a lejátszás indítása során nem kell minden alkalommal újra lekérnie az adatokat.

```
# Mennyi ideig használja fel újra a műsorok és epizódok listáját (percben).
# Alapértelmezett érték: 60. A 0 érték beállításával minden alkalommal lekérdezi a szolgáltatást.
audio_addict_tree_cache_ttl_minutes = 60
```

Hosszabb időtartam esetén gyorsabb a böngészés, rövidebb időtartam esetén viszont hamarabb megjelennek az újonnan közzétett epizódok. Az UMS által kapott hivatkozások az alapértelmezett egy óránál jóval tovább érvényesek, ezért nincs szükség arra, hogy ezt az értéket alacsonyan tartsd.

## Élő adások címei

Az Audio Addict rádióállomások nem közlik az aktuálisan lejátszott szám címét magában az adatfolyamban. Az UMS ehelyett lekérdezi az adatokat a szolgáltatástól, majd továbbítja az eredményt a lejátszónak, így továbbra is láthatod, hogy éppen mi szól. Erről az Internetes rádió és az élő adások címei című leírásban olvashatsz.

```
# Élő adások címeinek továbbítása az Audio Addict állomásokhoz. Alapértelmezés szerint bekapcsolva.
audio_addict_icy_metadata = TRUE
```

## Válogatott lejátszási listák

A válogatott lejátszási listák a fiókodban található zeneszámokat játsszák le egymás után. Amikor a lejátszási lista a végére ér, az UMS leállás helyett újraindíthatja a lejátszást:

```
# A válogatott lejátszási lista újraindítása a végére érve. Alapértelmezés szerint kikapcsolva.
audio_addict_playlist_loop = FALSE
```

## Az összes beállítás áttekintése

| Beállítások                           | Alaphelyzet | Cél                                                      |
| ------------------------------------- | ----------- | -------------------------------------------------------- |
| `audio_addict_user`                   | —           | Fióknév                                                  |
| `audio_addict_pass`                   | —           | Jelszó                                                   |
| `audio_addict_europe`                 | `TRUE`      | Az európai streamingkiszolgáló előnyben részesítése      |
| `audio_addict_icy_metadata`           | `TRUE`      | Élő adások címeinek továbbítása a lejátszónak            |
| `audio_addict_episodes_per_container` | `20`        | Epizódok száma csoportonként a további bontás előtt      |
| `audio_addict_tree_cache_ttl_minutes` | `60`        | A műsor- és epizódlisták újrafelhasználásának időtartama |
| `audio_addict_playlist_loop`          | `FALSE`     | Válogatott lejátszási lista ismétlése a végére érve      |
