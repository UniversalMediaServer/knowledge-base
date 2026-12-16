# Betyg och gillamarkeringar

UMS kan spara dina musikbetyg på en skala från noll till fem stjärnor. Om kontrollpunkten har knappar för betyg kan du sätta och ändra dem medan du lyssnar.

Gillamarkeringar använder samma betygsskala. **Gilla motsvarar fem stjärnor** och **ogilla motsvarar noll**. Om din kontrollpunkt visar ett hjärta i stället för stjärnor sparas samma värde på samma plats. Därför överensstämmer betyget och hjärtmarkeringen alltid.

## Var betyget sparas

Betyget sparas i UMS-databasen och knyts där till objektet. Det är oberoende av filen. Det innebär två saker:

- Du kan även betygsätta sådant som saknar egna betygsfält, till exempel en internetradiostation eller en ljudfil vars taggar inte stöder betyg.
- Om du redigerar samlingens taggar med ett annat verktyg behålls betygen du har satt i UMS.

Vill du att även andra program ska kunna läsa betygen kan du låta UMS skriva till filens tagg när du betygsätter något:

```
# Skriv även betyget i filens tagg. Av som standard.
audio_update_rating_tag = TRUE
```

Det gäller bara filer som har stöd för betyg, och först från det att du aktiverar inställningen. Tidigare betyg skrivs inte till filerna i efterhand.

Om du vill behålla ett betyg när databasen byggs om, eller ta med det när du kopierar en spellista, kan du lagra det i själva spellistfilen. Se [Direktiv för spellistor](./playlist-directives).

## Mappen Mina album

Album du har gillat samlas i en mapp som heter **Mina album**. Mappen uppdateras automatiskt. Ett album visas när du gillar det och försvinner när du tar bort gillamarkeringen.

Som standard ligger mappen tillsammans med övriga ljudmappar i mediebiblioteket. Om du använder den ofta kan du låta den visas på översta nivån:

```
# Visa mina album i rotmappen. Av som standard.
audio_likes_visible_root = TRUE
```

## Sök efter betyg

UMS anger betyg som en sökbar egenskap. En kontrollpunkt kan därför söka på betyg på samma sätt som den söker på titel eller artist. En sökning efter fem stjärnor ger träff på det som visas i mappen Mina album. Det går också att söka efter andra betyg.

Sökningen matchar ett **exakt** värde. Det går inte att söka efter ”minst fyra stjärnor” med en enda fråga. En kontrollpunkt med ett sådant filter måste söka efter varje betyg för sig och sammanställa resultaten.

Betygen hämtas från databasen. Därför hittar sökningen även objekt som saknar ett betyg i själva filen, till exempel radiostationer.

## Säkerhetskopiera betygen

Betyg och gillamarkeringar sparas i databasen. Det är klokt att säkerhetskopiera dem inför större ändringar. UMS kan exportera och importera dem, så att du även kan flytta dem till en annan installation. I avsnittet om [UMS UPnP-tjänst](./ums-extended-service) beskrivs de åtgärder som kontrollpunkten använder för detta.
