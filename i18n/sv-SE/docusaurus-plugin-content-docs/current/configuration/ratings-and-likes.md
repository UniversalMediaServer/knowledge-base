# Betyg och likes

UMS kan komma ihåg hur du betygsätter din musik, från noll till fem stjärnor, och kontrollpunkter som erbjuder
betygsknappar kan ställa in och ändra dessa värden medan du lyssnar.

Gillar är inte en separat mekanism. En **gillar är ett betyg på fem stjärnor**, en **ogillar är noll**. Om
din kontrollpunkt visar ett hjärta istället för stjärnor, den skriver samma värde på samma plats,
varför de två aldrig motsäger varandra.

## Där ett betyg hålls

Betyget finns i UMS-databasen, bifogat till objektet snarare än till filen. Det har två
konsekvenser värda att veta:

- Det fungerar för saker som inte har någonstans att lagra sina egna betyg - en internetradiostation,
  till exempel, eller ett ljudformat vars taggar inte har något betygsfält.
- Den är oberoende av filen, så att tagga om din samling med ett annat verktyg skrivs inte över
  vad du betygsatt i UMS.

Om du hellre vill ha betyget i filerna också, så att andra program kan se det, så kan UMS
skriv det i taggen när du betygsätter något:

```
# Skriv även betyget i filens tagg. Av som standard.
audio_update_rating_tag = TRUE
```

Detta gäller bara för filer som kan ha ett betyg, och bara från det ögonblick du slår på det - det gör det
inte gå tillbaka och skriv ut betyg du ställt in tidigare.

Ett betyg som måste överleva en ombyggd databas, eller resa med en spellista som du kopierar någon annanstans,
hör hemma i spellistfilen istället. Se [Playlist-direktiv](./playlist-directives).

## Mappen Mina album

Album du har gillat samlas i en mapp som heter **Mina album**. Den fylls automatiskt:
gilla ett album och det dyker upp, ta bort liken och det är borta igen.

Som standard finns mappen inne i mediebiblioteket med de andra ljudmapparna. Om du sträcker dig efter
det ofta kan du visa det på översta nivån istället:

```
# Visa mina album i rotmappen. Av som standard.
audio_likes_visible_root = TRUE
```

## Söker efter betyg

UMS tillkännager betyget som en av fastigheterna det går att söka på, så en kontrollpunkt kan fråga
för det på samma sätt som det ber om en titel eller en artist. En begäran om allt med fem stjärnor
hittar vad mappen Mina album visar; alla andra värden fungerar också.

Sökningen matchar ett **exakt** värde. Det finns inget sätt att be om "fyra stjärnor eller bättre" i en
begäran — en kontrollpunkt som erbjuder ett sådant filter måste fråga efter varje värde separat och sätta
svarar tillsammans själv.

Betygen läses från databasen, så sökningen hittar också objekt som inte har något betyg i sin
fil, såsom radiostationer.

## Säkerhetskopierar dem

Eftersom betyg och likes finns i databasen är de värda att ha en kopia av innan något annat
drastiskt händer med det. UMS kan dela ut och ta in dem igen, vilket också gör det möjligt att
flytta dem till en annan installation. Den
[UMS UPnP-tjänst](./ums-extended-service) listar de åtgärder som en kontrollpunkt använder för
det.
