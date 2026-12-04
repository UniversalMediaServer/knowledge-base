# Söka

När en kontrollpunkt erbjuder en sökruta, filtrerar den inte listan den redan har. Den skickar
sök till UMS som ett UPnP-kriterium såsom `dc:title innehåller "beatles"`, och UMS svarar med
matchande föremål. Hur det kriteriet omvandlas till en fråga är vad inställningarna på den här sidan styr.

## De två sökmotorerna

UMS kan svara på en sökning på två sätt:

- **Fulltextindex (standard).** UMS håller ett Lucene-index bredvid databasen och söker efter det.
  Det är snabbt även på stora bibliotek och det är det som gör partiella ord och stavfeltolerans möjlig.
- **Vanlig databassökning.** En rak SQL-fråga. Långsammare på stora bibliotek och det matchar bara
  vad som bokstavligen finns där, men det har inget index som går inaktuellt.

Fulltextindexet täcker filnamnet för varje mediefil, och för ljud även låttiteln,
album, artist, albumartist, kompositör, dirigent och genre.

UMS växlar till databassökning på egen hand när en kontrollpunkt skickar ett kriterium till indexet
kan inte svara, så det är sällan nödvändigt att stänga av indexet.

```
# Använd fulltextindexet. FALSE faller tillbaka till en vanlig databassökning.
search_lucene_use_engine = TRUE
```

## Söker efter en del av ett ord

De flesta sökrutor skickar ett "innehåller"-kriterium medan du fortfarande skriver. UMS vänder på varje ord
din input till två alternativ samtidigt:

- en **prefix** matchning, så "beat" hittar redan _Beatles_ innan du avslutar ordet
- en **fuzzy** match, så `beatlse` hittar fortfarande _Beatles_ trots stavfelet

```
# Tolerera stavfel utöver matchande prefix.
search_lucene_contains_fuzzy = TRUE
```

Båda inställningarna matchar prefix. De skiljer sig åt i vad de annars matchar:

|                                    | "TRUE" (standard) | "FALSKT". |
| ---------------------------------- | ----------------- | --------- |
| "beat" hittar _Beatles_            | ja                | ja        |
| `beatlse` hittar _Beatles_         | ja                | inga      |
| orelaterade resultat på kort input | möjlig            | inga      |

Den sista raden är anledningen till att inställningen finns. Skrivfelstolerans tillåter upp till två fel, saknas eller
extra bokstäver, och på ett kort ord som når förvånansvärt långt: att söka efter `ranz` returnerar också
allt som heter _Jazz_, eftersom två byten tar dig från den ena till den andra. Om det ljudet
stör dig mer än stavfelstoleransen hjälper, ställ in den på "FALSK".

Två detaljer värda att veta:

- Ett prefix används endast från och med **tre tecken**. En eller två bokstäver skulle matcha en stor del av
  biblioteket utan att berätta något som stavfelstoleransen inte redan hittar.
- Genom att sätta din inmatning inom citattecken söker du istället efter **orden bredvid varandra**, vilket
  är användbart när de enskilda orden är vanliga men kombinationen inte är det.

## Söker efter ett exakt värde

Vissa kriterier kräver ett exakt värde snarare än en del av ett – en kontrollpunkt som bläddrar efter genre
skickar `upnp:genre = "Jazz"`, till exempel. Som standard tas det bokstavligt.

```
# Tål även stavfel i exakta matchningar. Av som standard.
search_lucene_equal_fuzzy = FALSK
```

Om du aktiverar detta gör att exakta jämförelser också tolererar stavfel. Det är sällan det man vill, för
dessa kriterier kommer vanligtvis från själva kontrollpunkten snarare än från något du skrivit, och
ett värde som är nästan rätt behandlas sedan tyst som rätt.

## Anteckningar

Sökning ignorerar versaler. "chapitre", "Chapitre" och "CHAPITRE" ger samma resultat.

Om en sökning inte ger det du förväntar dig, visar felsökningsloggen frågan UMS byggd från din
input, på en rad som börjar med `lucene söksträng är`. Jämför det med vad du brukar skriva
förklarar resultatet på plats.
