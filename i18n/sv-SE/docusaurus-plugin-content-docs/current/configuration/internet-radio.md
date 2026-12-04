# Internetradio och livetitlar

En internetradiostation skickar inte bara ljud, den meddelar också spåret den spelar rätt
nu. UMS plockar upp det meddelandet och skickar det vidare, så att din kontrollpunkt kan visa vad som är
för närvarande i luften istället för bara stationens namn.

Detta fungerar för radioströmmar som du har lagt till i en spellista och för stationerna i
[Audio Addict Network](./audio-addict).

## Hur titeln når din spelare

Det finns två sätt som en titel kan resa, och UMS använder det som passar:

- Spelare som ber om in-band metadata får titeln invävd i ljudströmmen, på samma sätt som internet
  radio har alltid gjort det.
- Spelare som inte frågar: Eftersom UMS läser själva meddelandet och skjuter det till kontrollpunkten separat, live-titeln
  visas även med spelare som inte vet något om radiometadata.

Det finns ett fall utan livetitlar: om UMS måste **koda om** strömmen för din spelare
titel kan inte vävas in, eftersom omkodaren producerar ljudet och inte vet något om
stationens meddelanden. Strömmar som spelas direkt — vilket är normalfallet för MP3 och AAC
stationer — är opåverkade.

## Tolkning av meddelandet

Stationer meddelar en enda textrad, och det finns ingen regel som säger vilken del som är artisten.
Den gemensamma konventionen är:

```text
Miles Davis - Så vad
```

men vissa stationer sätter stationsnamnet i slutet istället:

```text
So What - Jazz Radio på example.com
```

Tagen som "artist first", skulle den andra raden lista _So What_ som artist. UMS tittar därför på
delen efter det sista strecket och behandlar det som ett stationsnamn, inte en artist, när någon av dessa
gäller:

- den innehåller något som ser ut som en webbadress, till exempel `example.com`
- den liknar det stationsnamn som UMS redan känner till från din spellista
- det liknar värdnamnet för streamadressen, ignorerar generiska delar som "stream", "lyssna".
  eller "radio".

Om ingen av dem gäller tas den första delen som artist, vilket är den vanliga konventionen.

## Korrigera en station för hand

Reglerna ovan gör det rätt för de flesta stationer, men en station kan alltid bryta mot dem - ett programnamn
i slutet, en ovanlig separator eller en artist vars namn råkar innehålla en domän. För de,
berätta för UMS uttryckligen med en `#EXTICYORDER:` rad i spellistan, direkt ovanför strömmen:

```text
#EXTM3U
#EXTINF:-1,Jazzradio
#EXTICYORDER:titel-först
http://stream.example.com/jazz.mp3
```

| Värde           | Menande                                                           |
| --------------- | ----------------------------------------------------------------- |
| "auto".         | Beslut automatiskt, enligt beskrivningen ovan. Detta är standard. |
| "artist-first". | Läs alltid meddelandet som _Artist - Titel_.                      |
| "titel först".  | Läs det alltid som _Titel - Station_.                             |

Ett okänt värde behandlas som "auto". Inställningen gäller för den ena stationen; se
[Playlist-direktiv](./playlist-directives) för hur sådana rader fungerar i allmänhet.

Om din kontrollpunkt erbjuder ett sätt att byta ordning medan du lyssnar, kan den ställa in samma värde
genom UMS, och UMS skriver in det i spellistfilen så att valet överlever en omstart.

## Audio Addict stationer

Stationer i Audio Addict Network meddelar inte sina titlar i strömmen. UMS frågar
tjänsten för det aktuella spåret istället och levererar det på samma sätt, så beteendet är identiskt
från utsidan.

```
# Skicka livetitlar för Audio Addict-stationer. På som standard.
audio_addict_icy_metadata = TRUE
```

Stäng av detta om en spelare till dig reagerar dåligt på metadata i bandet; titlarna skjuts till
kontrollpunkten är opåverkad av den.
