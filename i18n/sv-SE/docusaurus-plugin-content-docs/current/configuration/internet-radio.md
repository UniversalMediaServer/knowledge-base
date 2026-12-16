# Internetradio och aktuell låttitel

En internetradiostation skickar både ljud och uppgifter om vilket spår som spelas just nu. UMS läser uppgifterna och skickar dem vidare, så att kontrollpunkten kan visa både stationsnamnet och vad som spelas.

Detta fungerar för radioströmmar som du har lagt till i en spellista och för stationerna i
[Audio Addict Network](./audio-addict).

## Hur titeln når din spelare

UMS kan överföra titeln på två sätt och väljer det som passar spelaren:

- När spelaren begär metadata i själva ljudströmmen skickas titeln den vägen, som den traditionellt har gjort i internetradio.
- Om spelaren inte begär metadata läser UMS ändå titeln och skickar den separat till kontrollpunkten. Där kan du se vad som spelas även om spelaren saknar stöd för radiometadata.

Det finns ett undantag. Om UMS måste **omkoda** strömmen för din spelare kan titeln inte läggas in i ljudströmmen. Omkodaren skapar ljudet men har inte tillgång till stationens titeluppgifter. Strömmar som kan spelas upp direkt påverkas inte. Det gäller normalt stationer som sänder i MP3 eller AAC.

## Tolkning av meddelandet

Stationer skickar en enda textrad, och det finns ingen fast regel för vilken del som anger artisten.
Vanligen ser raden ut så här:

```text
Miles Davis - So What
```

Vissa stationer placerar i stället stationsnamnet sist:

```text
So What - Jazz Radio on example.com
```

Om UMS alltid tolkade den första delen som artist skulle _So What_ visas som artist i det andra exemplet. Därför tolkar UMS texten efter det sista bindestrecket som ett stationsnamn när något av följande gäller:

- den innehåller något som ser ut som en webbadress, till exempel `example.com`
- den liknar det stationsnamn som UMS redan känner till från din spellista
- den liknar värdnamnet i strömmens adress när man bortser från vanliga delar som `stream`, `listen` och `radio`

Annars tolkas den första delen som artist, vilket är vanligast.

## Korrigera en station för hand

Reglerna fungerar för de flesta stationer. Undantag kan exempelvis uppstå om raden slutar med ett programnamn, om stationen använder ett ovanligt skiljetecken eller om artistnamnet råkar innehålla ett domännamn. I sådana fall kan du ange ordningen på en rad med `#EXTICYORDER:` i spellistan, direkt ovanför strömmens adress:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTICYORDER:title-first
http://stream.example.com/jazz.mp3
```

| Värde          | Betydelse                                                                  |
| -------------- | -------------------------------------------------------------------------- |
| "auto".        | Bestäm ordningen automatiskt enligt beskrivningen ovan. Detta är standard. |
| `artist-first` | Läs alltid meddelandet som _Artist - Titel_.                               |
| `title-first`  | Läs det alltid som _Titel - Station_.                                      |

Ett okänt värde behandlas som `auto`. Inställningen gäller bara den stationen. I [Direktiv för spellistor](./playlist-directives) kan du läsa mer om hur sådana rader fungerar.

Om din kontrollpunkt låter dig ändra ordningen medan du lyssnar kan den ange samma värde via UMS. UMS skriver det i spellistan så att det sparas även efter omstart.

## Stationer i Audio Addict

Stationer i Audio Addict Network meddelar inte sina titlar i strömmen. UMS hämtar i stället uppgifter om det aktuella spåret från tjänsten och skickar dem vidare som vanligt. För dig som lyssnar fungerar det på samma sätt.

```
# Skicka aktuell låttitel för Audio Addict-stationer. På som standard.
audio_addict_icy_metadata = TRUE
```

Stäng av detta om en spelare får problem med metadata i ljudströmmen. Titlarna som skickas till kontrollpunkten påverkas inte.
