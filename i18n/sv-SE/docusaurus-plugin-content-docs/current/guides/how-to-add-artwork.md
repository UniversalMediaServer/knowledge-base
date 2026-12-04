# Hur man lägger till konstverk

Du kan lägga till dina egna konstverk för mappar och spellistor så att din frontend visar anpassade miniatyrer istället för allmänna standardbilder.

Den här guiden förklarar:

- vilka bildformat som stöds
- hur man namnger konstfiler
- var dessa filer ska placeras
- vad som händer när en spellistabild saknas

## Bildformat som stöds

UMS stöder dessa bildformat för mappar och spellistor:

- `webp`
- `png`
- "jpeg".
- `jpg`
- "bmp".
- `gif`

## Mapp

För att ställa in konstverk för en mapp, placera en bildfil med namnet `folder.ext` i den mappen.

Ersätt `.ext` med en av de tillägg som stöds.

Exempel:

- `folder.webp`
- `folder.jpg`
- `folder.png`

### Använd befintliga filnamn som `cover.jpg`

Du kan definiera alternativa namn för mappbilder. Att leta efter
`cover.jpg` eller `front.png`, lägg till den här raden i `UMS.conf` i din UMS-profilmapp och starta sedan om UMS.

```ini
folder_thumbnail_names = omslag, framsida
```

Ange namnen utan filtillägg och separera dem med kommatecken. Matchning ignoreras
versaler, så "cover" matchar också "Cover.JPG".

Med den här inställningen söker UMS först efter `folder.*`, sedan `cover.*`, sedan `front.*` och slutligen
bilder som stöds med "albumart" i filnamnet. Lämna inställningen tom för att använda standarden
mappkonstuppslag.

Den valda bilden kan också fungera som reservgrafik för spår i mappen och för lokalt
spellistor i samma katalog.

## Spellistor

För att ställa in konstverk för en spellista, använd samma basfilnamn som spellistfilen.

Exempel:

- Spellista fil: `Jazz.m3u8`
- Konstverksfil: `Jazz.jpg` (eller `Jazz.webp`, `Jazz.png` och så vidare)

För en lokal spellista kontrollerar UMS dessa källor i ordning.

1. En bild med exakt samma basfilnamn som spellistan, till exempel "Jazz.jpg" för "Jazz.m3u8".
2. Konstverk som tilldelats den spellistan via en kompatibel kontrollpunkt.
3. Katalogens konstverk, som kan komma från `folder.*`, ett namn i
   `folder_thumbnail_names`, eller en `albumart`-bild.

## Exempel på mappstruktur

Använd detta som referens:

```text
Musik/
|-- folder.jpg
|-- Jazz/
|   |-- folder.png
|   |-- Jazz.m3u8
|   |-- Jazz.jpg
|   |-- Smidig.m3u8
|   `-- smooth-track01.mp3
`-- Rock/
    |-- folder.webp
    |-- RockHits.m3u8
    `-- spår01.mp3
```

I det här exemplet:

- `Music/folder.jpg` är konstverket för mappen "Music" på översta nivån.
- `Music/Jazz/folder.png` är konstverket för mappen `Jazz`.
- `Music/Jazz/Jazz.jpg` används för spellistan `Jazz.m3u8`.
- `Music/Jazz/Smooth.m3u8` har ingen matchande `Smooth.*`-bild, så mappen `Jazz` används.

## Webbströmmar i en spellista

Namnreglerna ovan fungerar eftersom det finns en fil att lägga bilden bredvid. En internetradio
station eller någon annan webbadress som listas i en spellista har ingen sådan fil, så den behöver ett annat sätt
för att bära dess konstverk: en `#EXTIMG:`-linje som pekar på bilden.

Sätt raden direkt **ovanför** posten den tillhör, på samma sätt som `#EXTINF:` fungerar. Det gäller
endast nästa post, så varje ström får sin egen rad:

```text
#EXTM3U
#EXTINF:-1,Jazzradio
#EXTIMG:https://example.com/stations/jazz-radio.png
http://stream.example.com/jazz.mp3

#EXTINF:-1,Rockradio
#EXTIMG:https://example.com/stations/rock-radio.jpg
http://stream.example.com/rock.mp3
```

UMS laddar ner bilden en gång, lagrar den och använder den för den strömmen från och med då. Det hämtar inte
det igen vid varje start.

Vad linjen accepterar:

- En **absolut** adress. `https://example.com/cover.png` fungerar, `cover.png` och `../art/cover.png`
  gör inte — en relativ sökväg ignoreras och strömmen behåller standardbilden.
- En `data:` URI, om du hellre vill behålla bilden i spellistfilen än att vara värd för den någonstans.
- Endast spellistor ".m3u" och ".m3u8". Andra spellistformat har ingen plats att sätta linjen.

Att använda versaler i själva direktivet spelar ingen roll, `#EXTIMG:` och `#extimg:` fungerar båda.

### Låt UMS skriva raden åt dig

Om din kontrollpunkt kan ställa in teckningen för en post, behöver du inte redigera spellistan för hand.
UMS skriver raden `#EXTIMG:` i själva spellistfilen, och först efter att den har lyckats
laddade bilden — så en trasig adress lämnar filen orörd istället för att lagra en död länk.

Eftersom konstverket sedan finns i spellistfilen snarare än bara i databasen, överlever det en
ombyggd databas och reser med filen när du kopierar spellistan någon annanstans.
