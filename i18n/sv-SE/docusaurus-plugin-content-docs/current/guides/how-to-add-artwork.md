# Lägg till omslagsbilder

Du kan lägga till egna omslagsbilder för mappar och spellistor. Då visas dina bilder som miniatyrbilder i spelaren i stället för standardbilderna.

Den här guiden beskriver:

- vilka bildformat som stöds
- hur du namnger bildfilerna
- var dessa filer ska placeras
- vad som händer när en spellista saknar omslagsbild

## Bildformat som stöds

UMS stöder följande bildformat för omslagsbilder till mappar och spellistor:

- `webp`
- `png`
- "jpeg".
- `jpg`
- "bmp".
- `gif`

## Mapp

Om du vill ge en mapp en omslagsbild lägger du en bildfil med namnet `folder.ext` i mappen.

Ersätt `.ext` med en filändelse som stöds.

Exempel:

- `folder.webp`
- `folder.jpg`
- `folder.png`

### Använd befintliga filnamn som `cover.jpg`

Du kan ange alternativa filnamn för mapparnas omslagsbilder. Om du vill att UMS ska leta efter `cover.jpg` eller `front.png` lägger du till följande rad
i `UMS.conf` i din profilmapp och startar sedan om UMS.

```ini
folder_thumbnail_names = cover, front
```

Ange namnen utan filtillägg och separera dem med kommatecken. Sökningen skiljer inte på stora och små bokstäver.
Därför matchar `cover` också `Cover.JPG`.

Med den här inställningen söker UMS först efter `folder.*`, sedan efter `cover.*` och därefter efter `front.*`. Sist söker UMS efter
bilder i format som stöds och med `albumart` i filnamnet. Lämna inställningen tom om du vill att UMS ska använda det vanliga sättet
att söka efter mappens omslagsbild.

Mappens bild kan också användas för spår och lokala spellistor i samma mapp
om de saknar egna omslagsbilder.

## Spellistor

Ge omslagsbilden och spellistfilen samma namn före filändelsen.

Exempel:

- Spellistfil: `Jazz.m3u8`
- Bildfil: `Jazz.jpg` (eller `Jazz.webp`, `Jazz.png` och så vidare)

För en lokal spellista söker UMS efter en bild i följande ordning.

1. En bild med exakt samma namn före filändelsen som spellistan, till exempel `Jazz.jpg` för `Jazz.m3u8`.
2. En omslagsbild som har tilldelats spellistan via en kompatibel kontrollpunkt.
3. Mappens omslagsbild. Den kan komma från `folder.*`, ett namn i
   `folder_thumbnail_names` eller en bild med `albumart` i filnamnet.

## Exempel på mappstruktur

Använd detta som referens:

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

I det här exemplet:

- `Music/folder.jpg` är omslagsbilden för den överordnade mappen `Music`.
- `Music/Jazz/folder.png` är omslagsbilden för mappen `Jazz`.
- `Music/Jazz/Jazz.jpg` används för spellistan `Jazz.m3u8`.
- Det finns ingen matchande `Smooth.*`-bild för `Music/Jazz/Smooth.m3u8`. Därför används omslagsbilden för mappen `Jazz`.

## Webbströmmar i en spellista

Namnreglerna ovan fungerar eftersom det finns en fil att lägga bilden bredvid. För en internetradiostation eller en annan webbadress i en spellista finns ingen lokal fil
att lägga bilden bredvid. Ange då omslagsbilden på en rad med `#EXTIMG:`
som pekar på bilden.

Sätt raden direkt **ovanför** posten den tillhör, på samma sätt som `#EXTINF:` fungerar. Raden gäller bara nästa post.
Varje ström behöver därför en egen rad:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTIMG:https://example.com/stations/jazz-radio.png
http://stream.example.com/jazz.mp3

#EXTINF:-1,Rock Radio
#EXTIMG:https://example.com/stations/rock-radio.jpg
http://stream.example.com/rock.mp3
```

UMS laddar ner bilden en gång, sparar den och använder den sedan för strömmen. Bilden behöver alltså inte hämtas
varje gång UMS startas.

Vad du kan ange på raden:

- En **absolut** adress. `https://example.com/cover.png` fungerar, men `cover.png` och `../art/cover.png` är relativa sökvägar.
  Om du anger en sådan sökväg ignoreras den och strömmen behåller standardbilden.
- En URI med schemat `data:` om du vill lagra bilden i själva spellistfilen.
- Funktionen stöds bara för spellistor i formaten `.m3u` och `.m3u8`. I andra spellistformat går det inte att lägga in en sådan rad.

Direktivet kan skrivas med stora eller små bokstäver. Både `#EXTIMG:` och `#extimg:` fungerar.

### Låt UMS skriva raden åt dig

Om du kan välja en omslagsbild för en post via din kontrollpunkt behöver du inte redigera spellistan för hand.
UMS lägger till raden `#EXTIMG:` i spellistfilen först när bilden har lästs in.
Om adressen inte fungerar lämnas filen orörd.

Eftersom omslagsbilden anges direkt i spellistfilen finns hänvisningen kvar även om databasen byggs om.
Den följer också med när du kopierar spellistan.
