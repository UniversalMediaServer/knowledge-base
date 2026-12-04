# RadioBrowser

Att lägga till en internetradiostation i en spellista innebär normalt att man letar efter dess streamadress
somewhere on the web and pasting it into a file. UMS can take that step off your hands: it is
ansluten till **RadioBrowser**, en community-underhållen katalog över internetradiostationer, och kan
search it and add a station for you.

Det finns inget att konfigurera. Katalogen används på begäran, och endast när du ber om det.

## Att hitta en station

Om din kontrollpunkt erbjuder en stationssökning frågar den UMS och UMS frågar RadioBrowser.
Stationer kan minskas med

- namn
- land
- språk
- tagg, till exempel en genre eller ett tema

Vilken av dessa din kontrollpunkt låter dig använda, och hur den presenterar dem, är upp till kontrollen
punkt. UMS tillhandahåller även möjliga värden för landet, språk och taggfilter, så en sådan
sökrutan kan erbjuda dem som en lista istället för att få dig att skriva dem.

Långa resultatlistor hämtas i portioner, så en bred sökning behöver inte överföras i ett
gå.

## Lägga till en station

När du väljer en station, skriver UMS en komplett post i spellistan du valde – inte bara
adress:

- **strömningsadressen**
- **stationsnamnet**, eller en egen titel om din kontrollpunkt låter dig ange en
- **stationslogotypen**, så att posten har en bild istället för en standardikon
- **stationsidentifieraren** från katalogen

Den sista är den intressanta delen. Den stannar i spellistfilen som en
[`#RADIOBROWSERUUID:` direktiv](./playlist-directives), vilket innebär att posten förblir kopplad till
katalogposten den kom ifrån. UMS använder den anslutningen för att fylla i detaljer som streamen själv gör
inte avslöja, såsom genren och bithastigheten.

Resultatet är en spellistfil som fortfarande läser som en vanlig spellista och fungerar i vilken annan spelare som helst:

```text
#EXTM3U
#EXTINF:-1,Jazzradio
#EXTIMG:https://example.com/logos/jazzradio.png
#RADIOBROWSERUUID:962cf2e0-0601-11e8-ae97-52543be04c81
http://stream.example.com/jazz.mp3
```

Du kan skriva en sådan post för hand också, om du känner till stationens identifierare. Lämnar
Directing out kostar dig bara de extra detaljerna; själva stationen spelar åt båda hållen.

## Efteråt

Stationen beter sig som alla andra poster i spellistan från och med då. Du kan betygsätta den, byta ut den
bild och korrigera hur dess livetitlar läses; se
[Internetradio och livetitlar](./internet-radio).
