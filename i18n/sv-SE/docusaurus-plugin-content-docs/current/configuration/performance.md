# Prestanda

Standardinställningarna är valda för att fungera bra även på enklare datorer. Om du har ett stort bibliotek och lediga processorkärnor kan det löna sig att se över några inställningar. En av dem har särskilt stor betydelse.

Ändra en sak i taget och följ resultatet. Varje inställning innebär en avvägning mellan resurser. Ett värde som hjälper en installation kan försämra prestandan i en annan.

## Läs in biblioteket parallellt

Innan UMS kan visa en fil behöver servern läsa dess metadata, hitta omslagsbilden och avgöra vad den enhet som begär filen behöver. Arbetet utförs av flera arbetstrådar och är det som främst avgör hur lång tid en genomsökning tar och hur snabbt en stor mapp öppnas.

```
# Antal filer som UMS bearbetar samtidigt. Standardvärdet är 4 och tillåtna värden är 1 till 64.
media_resolve_threads = 4
```

Arbetstrådarna väntar ofta på disken, databasen eller ibland nätverket. Därför kan fler trådar ge bättre prestanda även när du redan har fler trådar än processorkärnor. På en server med ett stort bibliotek är antalet processorkärnor, eller ett något högre värde, en rimlig utgångspunkt. Behåll standardvärdet på en mindre dator eller om UMS delar disk med andra program.

Inställningen styr även antalet databasanslutningar. Det är dubbla antalet trådar, men aldrig färre än tio anslutningar. Varje arbetstråd behöver kunna ansluta till databasen. Om du bara ökade antalet trådar skulle de behöva vänta på lediga anslutningar. Antalet anslutningar anpassas automatiskt, så du behöver inte ändra det separat.

## Databasminne

Databasen lagrar nyligen använda sidor i minnet. UMS avgör automatiskt hur mycket minne databasen får använda. Det fungerar bra i de flesta fall:

```
# Databasens cache i kB. Med standardvärdet -1 väljer UMS storleken.
database_media_cache_size = -1
```

Ytterligare två inställningar påverkar avvägningen mellan minnesanvändning och hastighet. Båda är avstängda som standard. Mät gärna vilken skillnad de gör på din server:

```
# Behåll databasindex i minnet.
database_media_use_memory_indexes = FALSE

# Låt cachen släppa ifrån sig minne när det behövs.
database_media_use_cache_soft = FALSE
```

Index i minnet gör uppslagningar snabbare men tar upp minne som då inte kan användas till annat.
Med en cache som kan släppa ifrån sig minne blir avvägningen den omvända. Systemet får tillbaka minne när det behövs, vilket hjälper på datorer med lite minne. I gengäld kan databasen behöva läsa in sidorna igen.

## Loggning

Som standard skriver UMS varje rad till loggen direkt. Buffring minskar arbetet med att skriva loggen:

```
# Samla loggrader i en buffert före skrivning. Av som standard.
logging_buffered = FALSE
```

Nackdelen märks just när du behöver loggen som mest. Om UMS tvångsavslutas eller kraschar går allt som finns kvar i bufferten förlorat. Loggen kan därför sluta före den händelse du undersöker och felaktigt ge intryck av att programmet hängt sig. Låt buffringen vara avstängd vid felsökning.

## Vad du kan mäta

Två mätvärden visar om ändringen hjälpte:

- Tiden det tar att söka igenom hela biblioteket. I loggen finns en rad som anger att genomsökningen är klar och hur många sekunder den tog.
- Tiden det tar att öppna den största mappen från en kontrollpunkt. Mät först efter en omstart och sedan en gång till direkt efteråt. Första gången måste UMS bygga upp mappen. Andra gången är det redan gjort. Det är den tidsskillnaden som inställningarna påverkar.
