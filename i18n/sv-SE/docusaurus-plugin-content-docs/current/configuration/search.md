# Sökning

När du söker från en kontrollpunkt filtrerar den inte bara den lista som redan visas. Den skickar ett sökvillkor till UMS via UPnP, till exempel `dc:title contains "beatles"`. UMS svarar med de objekt som matchar. Inställningarna på den här sidan styr hur UMS omvandlar villkoret till en sökfråga.

## De två sökmotorerna

UMS kan svara på en sökning på två sätt:

- **Fulltextindex (standard).** UMS använder ett separat Lucene-index för att söka i biblioteket.
  Det ger snabba sökningar även i stora bibliotek och gör det möjligt att hitta delar av ord och ord som har stavats fel.
- **Vanlig databassökning.** Sökningen görs direkt i databasen med en SQL-fråga. Det går långsammare i stora bibliotek och kräver att texten matchar exakt. I gengäld finns inget separat index som kan bli inaktuellt.

Fulltextindexet omfattar filnamnet för alla mediefiler. För ljud indexeras även låttitel, album, artist, albumartist, kompositör, dirigent och genre.

UMS växlar automatiskt till databassökning när en kontrollpunkt anger ett villkor som indexet inte kan hantera. Därför behöver du sällan stänga av indexet.

```
# Använd fulltextindexet. Välj FALSE för att söka direkt i databasen.
search_lucene_use_engine = TRUE
```

## Sök efter en del av ett ord

De flesta sökrutor skickar villkoret `contains` medan du skriver. För varje ord du skriver söker UMS efter två slags träffar samtidigt:

- träffar på ordets **början**. Om du skriver `beat` hittar du _Beatles_ redan innan du har skrivit färdigt ordet
- **ungefärliga** träffar. Även `beatlse` hittar _Beatles_, trots stavfelet

```
# Tolerera stavfel utöver matchande prefix.
search_lucene_contains_fuzzy = TRUE
```

Oavsett inställning söker UMS efter ord som börjar med söktexten. Skillnaden gäller övriga träffar:

|                                       | `TRUE` (standard) | "FALSKT". |
| ------------------------------------- | ----------------- | --------- |
| `beat` hittar _Beatles_               | ja                | ja        |
| `beatlse` hittar _Beatles_            | ja                | nej       |
| ovidkommande träffar vid korta sökord | kan förekomma     | nej       |

Den sista raden förklarar varför inställningen finns. Upp till två bokstäver kan vara felaktiga, saknas eller ha lagts till. För korta ord kan det ge oväntade träffar. Exempelvis hittar `ranz` allt som heter _Jazz_ eftersom det bara krävs två bokstavsbyten. Om du hellre slipper de ovidkommande träffarna än får hjälp med stavfel kan du ange `FALSE`.

Två detaljer värda att veta:

- Ett prefix används endast från och med **tre tecken**. Ett prefix på en eller två bokstäver skulle ge träff på en stor del av biblioteket utan att tillföra något utöver den ungefärliga matchningen.
- Sätt söktexten inom citattecken för att hitta **ord som står intill varandra**. Det är användbart när orden är vanliga var för sig men ovanliga tillsammans.

## Sök efter ett exakt värde

Vissa villkor anger ett exakt värde. När du bläddrar efter genre kan en kontrollpunkt exempelvis skicka `upnp:genre = "Jazz"`. Som standard söker UMS då efter precis det värdet.

```
# Tillåt stavfel även vid sökning efter exakta värden. Av som standard.
search_lucene_equal_fuzzy = FALSE
```

Om du aktiverar inställningen tolereras stavfel även vid sökning efter exakta värden. Det är sällan önskvärt eftersom kontrollpunkten vanligtvis skapar villkoren själv. Då kan ett snarlikt värde godtas som en träff utan att du märker det.

## Att tänka på

Sökningen gör ingen skillnad mellan stora och små bokstäver. `chapitre`, `Chapitre` och `CHAPITRE` ger samma resultat.

Om du får oväntade resultat kan du se vilken fråga UMS skapade av din sökning. Leta i felsökningsloggen efter en rad som börjar med `lucene search string is`. Om du jämför frågan med det du skrev brukar det bli tydligt varför du fick just de träffarna.
