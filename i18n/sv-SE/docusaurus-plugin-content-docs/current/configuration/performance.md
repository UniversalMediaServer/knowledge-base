# Prestanda

Standardinställningarna är valda för att vara säkra på blygsam hårdvara. På en maskin med ett stort bibliotek och kärnor
För att spara är några inställningar värda att besöka igen - och en av dem är viktigare än resten.

Ändra en sak i taget och se resultatet. Varje inställning här byter ut en resurs mot en annan,
så ett värde som hjälper en installation kan skada nästa.

## Läser biblioteket parallellt

Innan UMS kan presentera en fil måste den ta reda på vad den är: läsa metadata, hitta konstverket,
avgöra vad den begärande enheten behöver. Detta är den enskilt största faktorn för hur länge en skanning
tar och hur snabbt en stor mapp öppnas, och det görs av en pool av arbetartrådar.

```
# Hur många filer UMS fungerar på samtidigt. Standard 4, tillåtet 1 till 64.
media_resolve_threads = 4
```

Arbetet domineras av att vänta – på disken, på databasen, ibland på nätverket – alltså
fler trådar hjälper långt utöver antalet kärnor du har. På en server med ett stort bibliotek, en
värdet i området för kärnantalet eller högre är rimligt. På en liten maskin, eller en där UMS
delar skivan med något annat, lämna den ifred.

Den här inställningen gör också en storlek på poolen av databasanslutningar, som hålls på dubbelt så många
trådar och aldrig under tio. Det är medvetet: arbetartrådar behöver anslutningar, och höja
trådar utan anslutningar som hör med dem skulle lämna dem i kö för varandra. Eftersom
de två rör sig tillsammans, det finns inget separat att justera.

## Databasminne

Databasen lagrar nyligen använda sidor i minnet. Hur mycket den får använda avgörs automatiskt, och
det är normalt det rätta svaret:

```
# Databascache i KB. Standard -1, vilket låter UMS bestämma.
database_media_cache_size = -1
```

Ytterligare två omkopplare byter ut minne mot hastighet. Båda är avstängda som standard och båda är värda en
mätning snarare än en gissning:

```
# Håll databasindex i minnet.
database_media_use_memory_indexes = FALSK

# Låt cachen ge tillbaka minnet under press istället för att hålla det.
database_media_use_cache_soft = FALSK
```

Minnesindex gör uppslagningar snabbare till priset av minne som sedan inte är tillgängligt för något annat.
Den mjuka cachen är den motsatta handeln: den frigör minne när systemet behöver det, vilket behåller UMS
utan problem på en maskin som har ont om minne, till priset av att behöva läsa dessa sidor
igen efteråt.

## Skogsavverkning

Som standard skriver UMS varje utloggningsrad när det händer. Buffring gör loggning billigare:

```
# Samla loggrader innan du skriver ut dem. Av som standard.
logging_buffered = FALSK
```

Haken dyker upp precis när du behöver stocken som mest. Om UMS dödas eller kraschar, vad som än är
fortfarande i bufferten försvinner, så loggen kan sluta före den händelse du undersöker — och en
plötsligt slutande logg ser sedan ut som en frysning som aldrig hänt. Lämna buffring avstängd medan du jagar
ett problem.

## Vad man ska mäta

Två siffror talar om för dig om en förändring hjälpte:

- Hur lång tid tar en fullständig genomsökning av ditt bibliotek. Det finns i loggen, som en rad som rapporterar mediaskanningen
  slutfört och antalet sekunder det behövde.
- Hur lång tid det tar att öppna din största mapp i en kontrollpunkt, en gång efter en omstart och en gång
  igen direkt efteråt. Den första tiden inkluderar arbetet med att bygga mappen, den andra
  inte, och skillnaden är vad dessa inställningar verkar på.
