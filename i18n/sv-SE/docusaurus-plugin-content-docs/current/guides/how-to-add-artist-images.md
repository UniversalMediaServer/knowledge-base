# Lägg till artistbilder

När du bläddrar i ditt bibliotek efter artist kan UMS visa en bild för varje artist istället för en generisk
mappikon. Bilden hämtas från mappen med artistens namn och behöver alltså inte finnas i ljudfilerna.

## Hur UMS hittar bilden

Ange **en** katalog i UMS, nämligen den som innehåller undermapparna med artisternas namn. För varje artist söker UMS efter en undermapp med samma namn och använder den mappens omslagsbild.

```
# Katalogen med en undermapp för varje artist.
audio_artist_dir = /music/Albums
```

Om biblioteket till exempel ser ut så här:

```text
/music/Albums/
|-- Frank Sinatra/
|   |-- folder.jpg          <- bilden som visas för "Frank Sinatra"
|   `-- Come Fly with Me/
|-- Miles Davis/
|   |-- folder.jpg
|   `-- Kind of Blue/
`-- Zaz/
    `-- Paris/              <- folder.jpg saknas, så Zaz får standardikonen
```

Då visas artistbilder för _Frank Sinatra_ och _Miles Davis_, medan _Zaz_ får standardikonen.

Bilden i artistmappen följer de vanliga namnreglerna. Filen kan till exempel heta `folder.jpg`, `folder.png` eller `folder.webp`. Hela listan över format som stöds finns i [Lägg till omslagsbilder](/guides/how-to-add-artwork).

## Två villkor

En artistbild visas när båda villkoren är uppfyllda:

1. En undermapp i artistkatalogen har **exakt** samma namn som artisten. Stora och små bokstäver räknas som lika.
   För _Frank Sinatra_ hittas både `Frank Sinatra` och `frank sinatra`, men inte `Sinatra, Frank`. Namnet måste matcha hela mappnamnet, inte en del av det.
2. Mappen innehåller en egen bild.

Om något av villkoren inte är uppfyllt visar UMS standardikonen. Det betyder bara att UMS inte hittade någon bild att visa.

## Hitta artister som saknar bild

Snabbast är att titta direkt i filsystemet. Lista undermapparna i artistkatalogen och se vilka som saknar bildfil. På Linux eller macOS:

```bash
cd /music/Albums
for d in */; do
  find "$d" -maxdepth 1 -iname 'folder.*' | grep -q . || echo "no image: $d"
done
```

Varje rad som skrivs ut motsvarar en artist som kommer att visas med standardikonen.

Två orsaker är vanliga. Antingen saknar mappen en bild eller så skiljer sig mappnamnet från artistnamnet i taggarna. Det kan bero på en gästartist, en annan stavning eller att mappnamnet har formen _Efternamn, Förnamn_ medan taggarna har omvänd namnordning. Kontrollera först om namnen stämmer överens, så slipper du leta efter en bild som redan finns.

## Ange artistkatalogen från kontrollpunkten

Om kontrollpunkten har stöd för det kan du bläddra fram till artistkatalogen och välja den där. Då behöver du inte redigera konfigurationsfilen. UMS sparar sökvägen i båda fallen, så inställningen finns kvar även efter omstart.
