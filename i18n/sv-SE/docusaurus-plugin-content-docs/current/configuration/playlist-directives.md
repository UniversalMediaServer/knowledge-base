# Direktiv för spellistor

En post i spellistan är bara en adress. Det räcker till en fil på disk, där UMS kan läsa taggarna
och hitta omslaget bredvid, men inte för en internetradiostation: det finns ingen fil att läsa, så
konstverk, betyg och andra detaljer har ingenstans att bo.

Direktiv fyller denna lucka. De är kommentarsrader som bär den saknade informationen tillsammans med
posten, i själva spellistfilen.

## Hur ett direktiv skrivs

Sätt direktivet **direkt ovan** posten den tillhör, på samma sätt som `#EXTINF:` fungerar:

```text
#EXTM3U
#EXTINF:-1,Jazzradio
#EXTIMG:https://example.com/stations/jazz.png
#EXTRATERA:4
http://stream.example.com/jazz.mp3

#EXTINF:-1,Rockradio
#EXTIMG:https://example.com/stations/rock.png
http://stream.example.com/rock.mp3
```

Reglerna är desamma för alla:

- Ett direktiv gäller endast för **nästa post**. Flera direktiv kan föregå samma inträde, som
  ovan, och varje post behöver sina egna rader.
- Endast spellistor ".m3u" och ".m3u8". Andra spellistformat har ingen plats för dem.
- Versaler i direktivets namn spelar ingen roll: `#EXTIMG:` och `#extimg:` fungerar båda.
- Alla andra kommentarsrader lämnas ifred, så dina egna anteckningar i filen är säkra.

## Direktiven

| Direktiv              | Gäller          | Ändamål                                                         |
| --------------------- | --------------- | --------------------------------------------------------------- |
| `#EXTIMG:`            | nästa post      | Konstverk för en post som inte har någon fil att hämta den från |
| `#EXTRATERA:`         | nästa post      | Stjärnbetyg för det inlägget                                    |
| `#EXTICYORDER:`       | nästa post      | Hur man läser livetiteln på en radiostation                     |
| `#RADIOBROWSERUUID:`  | nästa post      | Identifierar en station i RadioBrowser-katalogen                |
| `#EXTPLAYLISTRATING:` | hela spellistan | Stjärnbetyg för själva spellistan                               |

### Konstverk

`#EXTIMG:` tar en absolut adress till en bild, som UMS laddar ner en gång och sedan använder för det
inträde. Se [Hur man lägger till konstverk](/guides/how-to-add-artwork) för detaljer och de godkända
formulär.

### Betyg

`#EXTRATING:` och `#EXTPLAYLISTRATING:` tar ett heltal från **0 till 5**. Den första betygsätter
posten som följer efter den, klassificerar den andra spellistan som en helhet och kan stå var som helst i filen.

```text
#EXTPLAYLISTRATING:5
#EXTM3U
#EXTINF:-1,Jazzradio
#EXTRATERA:4
http://stream.example.com/jazz.mp3
```

Ett betyg i filen är **startvärdet**, inte ett löpande rekord: UMS tillämpar det när posten
är inte betygsatt ännu och lämnar ett befintligt betyg ifred. Så att redigera filen ändrar ingenting för
något du redan har betygsatt i din kontrollpunkt – betygsätt det där istället, så uppdaterar UMS
linje för dig.

För en fil på disk är detta en bekvämlighet, eftersom betyget lagras i databasen och kan också
skrivas in i filens taggar. För en radiostation är det det enda hållbara hem betyget har: det
är det som låter betyget överleva en ombyggd databas och resa med spellistan när du kopierar den.

### Radiostations identitet

`#RADIOBROWSERUUID:` innehåller identifieraren som en station har i RadioBrowser-katalogen. Med den, UMS
kan slå upp ytterligare detaljer om stationen istället för att bara visa vad själva strömmen
avslöjar. Kontrollpunkter som erbjuder en stationsväljare skriver denna rad själva när du väljer en
station, så det finns sällan anledning att skriva det för hand.

### Titelordning

`#EXTICYORDER:` styr om en stations meddelande läses som _Artist - Titel_ eller som
_Titel - Station_. Se [Internetradio och livetitlar](./internet-radio).

## Direktiv UMS skriver själv

Du behöver inte redigera spellistor för hand. När din kontrollpunkt anger konstverk, ett betyg eller
titelordning, skriver UMS motsvarande rad i spellistfilen. Varje direktiv ersätts
individuellt, så att sätta ett skydd stör aldrig ett betyg och tvärtom, och att ta bort en
värde tar bara bort sin linje.

Konstverk skrivs först efter att bilden faktiskt har laddats, så en trasig adress lämnar den
fil orörd istället för att lagra en död länk.
