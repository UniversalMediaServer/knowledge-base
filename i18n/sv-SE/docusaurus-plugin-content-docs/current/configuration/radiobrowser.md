# RadioBrowser

När du lägger till en internetradiostation i en spellista behöver du vanligtvis leta upp strömmens adress på webben\noch klistra in den i en fil. UMS kan göra det åt dig via **RadioBrowser**, en katalog över internetradiostationer som underhålls av användarna. UMS kan söka i katalogen och lägga till den station du väljer.

Det finns inget att konfigurera. UMS använder katalogen först när du ber om det.

## Hitta en station

När du söker efter stationer från kontrollpunkten skickas sökningen till UMS, som i sin tur frågar RadioBrowser.
Du kan begränsa sökningen efter

- namn
- land
- språk
- tagg, till exempel en genre eller ett tema

Kontrollpunkten avgör vilka filter du kan använda och hur de visas. UMS tillhandahåller också möjliga värden för land, språk och taggar. Det gör att du kan välja från en lista i sökrutan.

Långa träfflistor hämtas i delar, så alla resultat från en bred sökning behöver inte överföras samtidigt.

## Lägg till en station

När du väljer en station skriver UMS en fullständig post i den valda spellistan. Posten innehåller följande:

- **strömningsadressen**
- **stationsnamnet**, eller en egen titel om din kontrollpunkt låter dig ange en
- **stationslogotypen**, så att posten har en bild istället för en standardikon
- **stationsidentifieraren** från katalogen

Identifieraren är särskilt användbar. Den sparas i spellistfilen med [direktivet `#RADIOBROWSERUUID:`](./playlist-directives). På så sätt behåller spellistan kopplingen till posten i stationskatalogen. UMS kan då hämta uppgifter från katalogen som strömmen saknar, till exempel genre och bithastighet.

Filen går fortfarande att läsa som en vanlig spellista och fungerar i andra spelare:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTIMG:https://example.com/logos/jazzradio.png
#RADIOBROWSERUUID:962cf2e0-0601-11e8-ae97-52543be04c81
http://stream.example.com/jazz.mp3
```

Du kan också skriva posten för hand om du känner till stationens identifierare. Om du utelämnar direktivet går stationen fortfarande att spela upp. Det är bara de extra uppgifterna som uteblir.

## Efteråt

När stationen har lagts till fungerar den som andra poster i spellistan. Du kan betygsätta stationen, byta bild och justera hur låttitlarna tolkas. Se [Internetradio och aktuell låttitel](./internet-radio).
