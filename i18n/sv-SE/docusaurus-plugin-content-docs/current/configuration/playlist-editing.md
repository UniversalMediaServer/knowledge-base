# Redigera spellistor från en kontrollpunkt

Spellistor är vanliga `.m3u8`-filer, och du kan alltid redigera dem i en textredigerare. Du kan även använda kontrollpunkten för att skapa en spellista, lägga till spåret du lyssnar på, ta bort ett spår eller byta namn på eller radera hela spellistan, utan att behöva redigera filen för hand.

Funktionen är **avstängd** som standard. När någon ändrar en spellista skrivs ändringen till din disk. Därför måste du själv tillåta det.

```
# Tillåt kontrollpunkter att skapa, ändra och ta bort objekt. Av som standard.
upnp_cds_write = TRUE
```

## Vad du kan göra

När funktionen är aktiverad kan du från en kontrollpunkt som stöder den

- skapa en ny spellista,
- lägga till ett objekt i en spellista, till exempel spåret som spelas just nu,
- ta bort ett objekt från en spellista,
- byta namn på eller ta bort en spellista.

Om du ser knappar för allt detta beror på din kontrollpunkt. UMS gör funktionerna tillgängliga. De används först när en kontrollpunkt begär det.

UMS sparar vanliga spellistfiler i dina delade mappar. De kräver ingen särskild UMS-databas. Du kan sedan öppna filerna i valfri textredigerare, kopiera dem till en annan spelare eller säkerhetskopiera dem. Uppgifter som en vanlig post saknar fält för, till exempel en stationslogotyp, sparas som [direktiv](./playlist-directives) i samma fil.

Anslutna kontrollpunkter meddelas när något ändras. Om du redigerar en spellista på en enhet visas den nya versionen på de andra utan att du behöver uppdatera vyn.

## Ladda upp filer

En annan inställning ger mer långtgående åtkomst. Den avgör om en enhet får skicka **filinnehåll** till UMS för att skrivas till disken.

```
# Tillåt oidentifierade enheter att skriva filer till disk. Av som standard.
anonymous_devices_write = TRUE
```

Låt inställningen vara avstängd om du inte har ett konkret behov av den. När inställningen är på kan en enhet i ditt nätverk skapa, ersätta och radera mediefiler i dina delade mappar även om UMS inte kan knyta enheten till en känd användare.
Det ger alla enheter som råkar finnas i nätverket omfattande behörighet. Därför finns en separat inställning för detta utöver den som tillåter redigering av spellistor.

## Båda inställningarna kan ändras på distans

En kontrollpunkt kan både läsa och ändra de två inställningarna på samma sätt som den läser andra UMS-inställningar. Du kan alltså aktivera spellisteredigering direkt i appen. Samtidigt kan alla enheter som når UPnP-tjänsten i nätverket ändra inställningen, oavsett vad du har angett i konfigurationsfilen.

Om du behöver begränsa åtkomsten kan du ange vilka enheter som får nå UMS. Se
[Säkerhet och integritet](/configuration/security-and-privacy).
