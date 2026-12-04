# Redigera spellistor från en kontrollpunkt

Spellistor är vanliga `.m3u8`-filer, och du kan alltid redigera dem i en textredigerare. UMS kan också
låt din kontrollpunkt göra det åt dig: skapa en spellista, lägg till spåret du lyssnar på, släpp
en du inte längre vill ha, byt namn på eller radera hela grejen - utan att röra en fil för hand.

Detta är avstängt **av** som standard. Att skriva till en spellista innebär att skriva till din disk, så det måste
vara något du tillåter medvetet snarare än något som helt enkelt är på.

```
# Tillåt kontrollpunkter att skapa, ändra och ta bort objekt. Av som standard.
upnp_cds_write = TRUE
```

## Vad blir möjligt

Med inställningen på kan en kontrollpunkt som stöder den

- skapa en ny spellista,
- lägg till ett objekt i en spellista, inklusive en som spelas upp just nu,
- ta bort ett objekt från en spellista,
- byta namn på eller ta bort en spellista.

Om du ser knappar för allt detta beror på din kontrollpunkt. UMS gör endast operationerna
tillgänglig; ingenting händer om inte något ber om det.

Vad UMS skriver är vanliga spellistfiler i dina delade mappar - inte poster i en databas som
bara UMS förstår. Du kan öppna dem i valfri redigerare efteråt, kopiera dem till en annan spelare, eller
spara dem i en säkerhetskopia. Ytterligare detaljer som en spellistpost inte kan uttrycka på egen hand, som t.ex
konstverk för en radiostation, lagras som [directives](./playlist-directives) i samma fil.

Ändringar meddelas för anslutna kontrollpunkter, så en spellista som redigerats på en enhet visar den nya
innehållet på de andra utan manuell uppdatering.

## Laddar upp filer

En andra inställning styr något annat och betydligt mer långtgående: om en enhet
kan skicka **filinnehåll** till UMS och få det skrivet till disk.

```
# Tillåt oidentifierade enheter att skriva filer till disk. Av som standard.
anonymous_devices_write = TRUE
```

Lämna detta om du inte har en konkret anledning. Det tillåter en enhet på ditt nätverk som UMS
kan inte tillskriva en känd användare att skapa, ersätta och ta bort mediefiler i dina delade mappar.
Det är en stor mängd förtroende att utsträcka till allt som råkar finnas på nätverket, och det är det
varför inställningen finns separat från redigering av spellistor istället för att inkluderas i den.

## Båda inställningarna kan ändras på distans

En kontrollpunkt kan läsa och ställa båda omkopplarna själv, på samma sätt som den läser alla andra UMS
inställning. Det är bekvämt – du kan aktivera redigering av spellistor från appen du redan har
— men det betyder också att värdet i din konfigurationsfil inte är det sista ordet: allt som kan
nå UPnP-tjänsten på ditt nätverk kan ändra det.

Om det är viktigt för dig, begränsa vilka enheter som överhuvudtaget kan nå UMS. Se
[Säkerhet och integritet](/configuration/security-and-privacy).
