# Változásértesítések

Ha valami megváltozik a médiatáradban, a csatlakoztatott alkalmazásoknak frissítés gomb megnyomása nélkül is értesülniük kell róla — anélkül, hogy néhány másodpercenként megkérdeznék az UMS-t, történt-e valami. Az UPnP ezt feliratkozásokkal oldja meg: az alkalmazás egyszer jelzi, hogy értesítéseket szeretne kapni, az UMS pedig szól neki, ha újdonság történik.

Ez mindkét irányban működik, és a két irány külön-külön szabályozható.

## Miről küld értesítést az UMS a médiatáraddal kapcsolatban?

A médiatár változásakor az UMS kétféle információt tesz közzé:

- egy **számlálót**, amely minden változáskor növekszik, jelezve a feliratkozónak, hogy történt valami
- a **megváltozott tárolók listáját**, amely megmutatja, pontosan mi változott

Ez mindkét irányban működik, és a két irány külön-külön szabályozható. An app that learns only "something changed" has to
reload; one that learns "this folder changed" reloads that folder and leaves the rest alone.

Both are announced at most a few times per second. A scan that imports a thousand files therefore
does not produce a thousand notifications — the changes are collected and reported as a handful of
messages.

Jellemző esetek, amikor ez történik:

- egy fájl megjelenik egy megosztott mappában, vagy eltűnik onnan
- egy vezérlőeszközről [szerkesztesz egy lejátszási listát](./playlist-editing)
- értékelsz valamit, mert ez megváltoztatja az értékelések mappáinak tartalmát
- borítókép kerül egy rádióállomáshoz vagy egy mappához

Whether your app acts on the news is up to the app. Most refresh the view you are looking at; some
only use the information when you open a folder again. If a change does not appear, it is worth
opening the folder anew before assuming it was not delivered.

## Mire figyel az UMS a lejátszóidon?

A másik irányban az UMS a **lejátszóidra** iratkozik fel, így nyomon követheti, mit csinálnak — mi szól éppen, szünetel-e a lejátszás, milyen a hangerő —, és vezérlési lehetőségeket is biztosíthat hozzájuk.

```
# A hálózaton lévő lejátszók követése. Alapértelmezés szerint bekapcsolva.
upnp_subscribe_services = TRUE
```

Hagyd bekapcsolva, ha az UMS-ből szeretnéd vezérelni a lejátszást.

Turn it off when playback is driven by a separate control point. In that arrangement UMS has no
business following and claiming control of the players: the control point is doing that, and two
parties steering the same device is a good way to get confusing results. Switching this off makes
UMS keep its hands off and simply serve the media.

Lásd a [Két- és háromeszközös elrendezések](./control-point-setups) című leírást az ilyen felépítés bemutatásához.
