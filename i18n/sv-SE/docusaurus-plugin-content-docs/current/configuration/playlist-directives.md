# Direktiv för spellistor

En post i en spellista består i sin enklaste form av en adress. Det räcker för en fil på disken, där UMS kan läsa taggarna och hitta omslagsbilden intill filen. En internetradiostation har däremot ingen fil där UMS kan läsa omslagsbild, betyg och andra uppgifter.

Sådana uppgifter kan i stället anges med direktiv. Ett direktiv är en kommentarsrad som sparar uppgifter om posten i själva spellistfilen.

## Så skriver du ett direktiv

Placera direktivet **direkt ovanför** den post det gäller, precis som med `#EXTINF:`:

```text
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTIMG:https://example.com/stations/jazz.png
#EXTRATING:4
http://stream.example.com/jazz.mp3

#EXTINF:-1,Rock Radio
#EXTIMG:https://example.com/stations/rock.png
http://stream.example.com/rock.mp3
```

Reglerna är desamma för alla:

- Ett direktiv gäller endast för **nästa post**. Flera direktiv kan stå före samma post, som i exemplet ovan. Varje post behöver egna direktivrader.
- Direktiven fungerar bara i spellistor i formaten `.m3u` och `.m3u8`. Andra spellistformat saknar stöd för dem.
- Du kan använda både stora och små bokstäver i direktivnamnet. Både `#EXTIMG:` och `#extimg:` fungerar.
- Övriga kommentarsrader bevaras, så du kan ha kvar dina egna anteckningar i filen.

## Direktiven

| Direktiv              | Gäller          | Syfte                                                           |
| --------------------- | --------------- | --------------------------------------------------------------- |
| `#EXTIMG:`            | nästa post      | Omslagsbild för en post som saknar en fil att hämta bilden från |
| `#EXTRATERA:`         | nästa post      | Postens betyg i stjärnor                                        |
| `#EXTICYORDER:`       | nästa post      | Hur uppgifter om det som spelas på radiostationen ska tolkas    |
| `#RADIOBROWSERUUID:`  | nästa post      | Identifierar en station i RadioBrowser-katalogen                |
| `#EXTPLAYLISTRATING:` | hela spellistan | Stjärnbetyg för själva spellistan                               |

### Omslagsbilder

Efter `#EXTIMG:` anger du bildens absoluta adress. UMS hämtar bilden en gång och använder den sedan för posten. Se [Lägg till omslagsbilder](/guides/how-to-add-artwork) för mer information och exempel på vilka adresser som stöds.

### Betyg

`#EXTRATING:` och `#EXTPLAYLISTRATING:` tar ett heltal från **0 till 5**. Det första direktivet anger betyget för nästa post. Det andra gäller hela spellistan och kan stå var som helst i filen.

```text
#EXTPLAYLISTRATING:5
#EXTM3U
#EXTINF:-1,Jazz Radio
#EXTRATING:4
http://stream.example.com/jazz.mp3
```

Betyget i filen är ett **startvärde**. UMS använder det bara om posten ännu inte har betygsatts. Ett befintligt betyg behålls. Om du redan har satt ett betyg i kontrollpunkten behöver du därför ändra det där. UMS uppdaterar då raden i filen åt dig.

För en fil på disken är detta praktiskt. Betyget lagras redan i databasen och kan även skrivas till filens taggar. För en radiostation är spellistan den enda beständiga lagringsplatsen för betyget. Därför finns betyget kvar om databasen byggs om och följer med om du kopierar spellistan.

### Radiostationens identifierare

`#RADIOBROWSERUUID:` innehåller identifieraren som en station har i RadioBrowser-katalogen. Med hjälp av identifieraren kan UMS hämta fler uppgifter om stationen än vad som ingår i strömmen. När du väljer en station i en kontrollpunkt med stationsväljare skriver kontrollpunkten raden åt dig. Du behöver sällan ange den själv.

### Titelordning

`#EXTICYORDER:` styr om en stations meddelande läses som _Artist - Titel_ eller som
_Titel - Station_. Se [Internetradio och aktuell låttitel](./internet-radio).

## Direktiv som UMS skriver automatiskt

Du behöver inte redigera spellistor för hand. När du anger en omslagsbild, ett betyg eller titelordningen i kontrollpunkten skriver UMS motsvarande rad i spellistan. Varje direktiv uppdateras för sig. Om du byter omslagsbild påverkas inte betyget och tvärtom. Om du tar bort ett värde försvinner bara dess rad.

UMS skriver bildens adress först när bilden har lästs in. Om adressen inte fungerar lämnas filen oförändrad.
