# Hur man lägger till artistbilder

När du bläddrar i ditt bibliotek efter artist kan UMS visa en bild för varje artist istället för en generisk
mappikon. Bilden kommer inte från ljudfilerna – den kommer från mappen som bär
konstnärens namn.

## Hur UMS hittar bilden

Du berättar för UMS **one** katalog: den vars undermappar är uppkallade efter dina artister. För en konstnär,
UMS letar sedan efter en undermapp med exakt det namnet och använder den mappens konstverk.

```
# Katalogen vars undermappar är uppkallade efter artisterna.
audio_artist_dir = /musik/Album
```

Så med ett sådant här bibliotek:

```text
/musik/Album/
|-- Frank Sinatra/
|   |-- folder.jpg <- bilden som visas för "Frank Sinatra"
|   `-- Kom och flyg med mig/
|-- Miles Davis/
|   |-- folder.jpg
|   `-- Kind of Blue/
`-- Zaz/
    `-- Paris/ <- no folder.jpg, så Zaz får standardikonen
```

_Frank Sinatra_ och _Miles Davis_ får sina bilder, _Zaz_ gör det inte.

Konstverket inuti artistmappen följer de vanliga reglerna, så filen heter `folder.jpg`,
`folder.png`, `folder.webp` och så vidare. Se [Hur man lägger till konstverk](/guides/how-to-add-artwork) för hela bilden
lista över format som stöds.

## Två villkor

En artistbild visas bara när båda är sanna:

1. En undermapp till artistkatalogen heter **exakt** som artisten, utan versaler.
   _Frank Sinatra_ hittar mappen "Frank Sinatra", och även "frank sinatra", men inte
   "Sinatra, Frank". Namnet måste matcha hela mappnamnet, inte en del av det.
2. Den mappen har sina egna konstverk.

Om någon av dem saknas, faller UMS tillbaka till standardikonen. Ingenting är trasigt – det finns helt enkelt inget
bild att visa.

## Ta reda på vilka artister som inte har någon

Den snabbaste kontrollen är på filsystemet: lista undermapparna i din artistkatalog och leta efter
de utan bildfil. På Linux eller macOS:

```bash
cd /musik/Album
för d i */; gör
  hitta "$d" -maxdepth 1 -iname 'mapp.*' | grep -q. || echo "ingen bild: $d"
gjort
```

Allt den skriver ut är en artist som visar standardikonen.

Två orsaker är vanliga. Antingen har mappen verkligen ingen bild ännu, eller så har mappnamnet och
artistnamnet i taggarna har glidit isär — en gästartist, en annan stavning eller ett namn skrivet
som _Efternamn, Förnamn_ på disk men tvärtom i taggarna. Det andra fallet är värt
kontrollera innan du går och letar efter en bild som redan finns där.

## Ställa in katalogen från din kontrollpunkt

Om din kontrollpunkt stöder det kan du peka UMS på artistkatalogen genom att bläddra till den och
väljer det där, istället för att redigera konfigurationsfilen. UMS lagrar själva vägen, så att
inställningen överlever en omstart i båda riktningarna.
